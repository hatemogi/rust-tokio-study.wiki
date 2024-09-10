## 소켓 연결 수락

TCP 소켓 연결을 받아보자. `tokio::net::TcpListener`를 써서 6379번 포트로 받아보겠다.

> 많은 Tokio의 타입이 러스트 표준 라이브러리의 동기식 타입과 같은 이름을 쓴다. `std`와 같은 API지만 `async fn`의 형태이다.

소켓 연결은 루프 안에서 받게 된다. 각 소켓을 처리하고 닫도록 하겠다. 우선은, 커맨드을 입력받아 표준 출력에 프린트 한 뒤, 에러를 응답을 하겠다.

`src/main`

```rust
use tokio::net::{TcpListener, TcpStream};
use mini_redis::{Connection, Frame};

#[tokio::main]
async fn main() {
    // 아래 주소에 리스너를 등록한다
    let listener = TcpListener::bind("127.0.0.1:6379").await.unwrap();

    loop {
        // 두번째 요소에는 새로운 연결의 IP와 포트번호가 담긴다
        let (socket, _) = listener.accept().await.unwrap();
        process(socket).await;
    }
}

async fn process(socket: TcpStream) {
    // `Connection`을 통해서 날것의 바이트 스트림이 아닌, Redis **프레임**을 받도록 하겠다.
    // `Connection`타입은 mini-redis에서 선언했다.
    let mut connection = Connection::new(socket);

    if let Some(frame) = connection.read_frame().await.unwrap() {
        println!("GOT: {:?}", frame);

        // 에러 응답
        let response = Frame::Error("unimplemented".to_string());
        connection.write_frame(&response).await.unwrap();
    }
}
```

 
## 동시성

지금 서버는 (에러만 응답한다는 점 외에도) 작은 문제가 있다. 들어오는 요청을 한번에 하나씩만 처리하고 있다. 새로운 연결이 수락되면, 서버는 accept 블록 안에서 멈춰있게 되는 상황이다.

동시에 여러 요청을 받을 수 있게 바꿔보자.

동시에 여러 연결을 처리하기 위해, 새 태스크(task)를 스폰(spawn)해서 각각의 연결을 담당토록 해보자. 

```rust
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:6379").await.unwrap();

    loop {
        let (socket, _) = listener.accept().await.unwrap();
        // A new task is spawned for each inbound socket. The socket is
        // moved to the new task and processed there.
        tokio::spawn(async move {
            process(socket).await;
        });
    }
}
```

## 태스크 Tasks

Tokio의 태스크는 비동기 그린 스레드이다. `async` 블록을 `tokio::spawn`에 넘겨서 만들 수 있다. `tokio::spawn` 함수는 `JoinHandle`을 반환하는데, 이를 통해 호출했던 부분에서 스폰된 태스크와 소통할 수 있다. `async` 블록이 반환값을 줄 수 있는데, `JoinHandle`에 `.await`를 이용해서 해당 값을 받을 수 있다.

예제 코드:

```rust
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async {
        // 비동기 작업
        "return value"
    });

    // 다른 일 진행

    let out = handle.await.unwrap();
    println!("GOT {}", out);
}
```

`JoinHandle`을 기다려서(await) `Result`를 받을 수 있다. 태스크를 실행하다가 오류가 발생하면, `JoinHandle`은 `Err`를 반환한다. 태스크가 패닉(panic)했거나, 런타임에 의해 강제로 취소됐거나 하는 경우다.

태스크는 스케쥴러가 관리해주는 실행 단위다. 태스크를 스폰(spawn)하면 Tokio 스케쥴러에게 보내지고, 스케쥴러는 해당 태스크가 할 일이 있을 때 실행해주는 것을 보장한다. 스폰된 태스크는 원래 스레드와 같은 스레드에서 실행될 수도 있고, 다른 런타임 스레드에서 실행될 수도 있다. 태스크가 스폰된 다음에 다른 스레드로 옮겨질 수도 있다.

Tokio의 태스크는 매우 가볍다. 내부적으로 64바이트 메모리 공간만 차지한다. 애플리케이션은 수천 태스크를 마음껏 스폰해도 된다. (수백만 수준은 좀 버겁겠지만)

### `'static` 바운드

Tokio 런타임에 태스크를 스폰할 때에는, 그 타입의 수명이 반드시 `'static`이어야 한다. 이는, 스폰된 태스크에는 태스크 밖에 있는 데이터의 참조값은 담을 수 없다는 뜻이 된다.

예를 들어, 아래의 코드는 컴파일되지 않는다.

```rust
use tokio::task;

#[tokio::main]
async fn main() {
    let v = vec![1, 2, 3];

    task::spawn(async {
        println!("Here's a vec: {:?}", v);
    });
}
```

```
error[E0373]: async block may outlive the current function, but
              it borrows `v`, which is owned by the current function
 --> src/main.rs:7:23
```

컴파일되지 않는 이유는, 기본적으로 변수들의 소유권이 비동기(async)블록으로 이동(move)되지 않기 때문이다. `v` 벡터가 여전히 `main` 함수에 소유된 상태로 남아있다. 그런데 `println!` 줄에서 v를 빌려쓰고 있다. 러스트 컴파일러가 7번째 줄을 `task::spawn(async move {`로 바꾸라고 알려주는데, 이는 컴파일러로 하여금 스폰된 태스크에 `v`의 소유권을 이전하도록 한다. 

### `Send` 바운드

`tokio::spawn`으로 스폰되는 태스크는 반드시 `Send`를 구현해야 한다. 그래야, Tokio 런타임이 태스크가 `.await`로 중단된 때에 다른 스레드로 옮길 수 있다. 

```rust
use tokio::task::yield_now;
use std::rc::Rc;

#[tokio::main]
async fn main() {
    tokio::spawn(async {
        // The scope forces `rc` to drop before `.await`.
        {
            let rc = Rc::new("hello");
            println!("{}", rc);
        }

        // `rc` is no longer used. It is **not** persisted when
        // the task yields to the scheduler
        yield_now().await;
    });
}
```

예를 들어, 위의 코드는 컴파일되고 잘 실행되지만, 아래의 코드는 그렇지 않다.

```rust
use tokio::task::yield_now;
use std::rc::Rc;

#[tokio::main]
async fn main() {
    tokio::spawn(async {
        let rc = Rc::new("hello");

        // `rc` is used after `.await`. It must be persisted to
        // the task's state.
        yield_now().await;

        println!("{}", rc);
    });
}
```

이 문제에 대해서는 다음 장에서 따로 설명하겠다.

## 값 보관

`process` 함수를 구현해서 들어오는 명령어를 처리해보자. `HashMap`을 써서 값을 보관하겠다. `SET` 명렁어는 `HashMap`에 값을 추가하고, `GET` 명령어는 값을 읽어오도록 한다. 더불어, 한 커넥션에서 여러 명령어를 받을 수 있도록 루프를 사용하겠다.

```rust
use tokio::net::TcpStream;
use mini_redis::{Connection, Frame};

async fn process(socket: TcpStream) {
    use mini_redis::Command::{self, Get, Set};
    use std::collections::HashMap;

    // hashmap을 써서 데이터를 보관하겠다
    let mut db = HashMap::new();

    // `mini-redis`에 구현한 Connection으로 소켓으로 들어온 프레임을 분석한다.
    let mut connection = Connection::new(socket);

    // `read_frame`으로 명령어를 받는다
    while let Some(frame) = connection.read_frame().await.unwrap() {
        let response = match Command::from_frame(frame).unwrap() {
            Set(cmd) => {
                // 값을 `Vec<u8>`로 저장한다.
                db.insert(cmd.key().to_string(), cmd.value().to_vec());
                Frame::Simple("OK".to_string())
            }
            Get(cmd) => {
                if let Some(value) = db.get(cmd.key()) {
                    // `Frame::Bulk`는 데이터가 `Bytes`타입이라고 여긴다. 
                    // 나중에는 다른타입으로 변환하겠지만, 여기서는,
                    // `into()`를 써서 `&Vec<u8>`를 `Bytes`로 변환한다.
                    Frame::Bulk(value.clone().into())
                } else {
                    Frame::Null
                }
            }
            cmd => panic!("unimplemented {:?}", cmd),
        };

        // 클라이언트에게 응답을 보낸다.
        connection.write_frame(&response).await.unwrap();
    }
}
```

서버를 시작시켜보자.

```sh
$ cargo run
```

다른 터미널 창에서, `hello-redis` 예제를 실행해보자.

```sh
$ cargo run --example hello-redis
```

그러면 결과는 아래와 같다.

```sh
got value from the server; result=Some(b"world")
```

이제 값을 저장하고 읽을 수 있게 됐다. 하지만 문제가 남아있는데, 여러 커넥션에 걸쳐서 데이터가 공유되지는 않고 있다는 점이다. 다른 소켓 연결에서 GET을 해보면 아무 값도 찾지 못할 것이다. 

다음 섹션에서 여러 소켓에 걸쳐서 데이터를 보관하도록 구현해보겠다.

