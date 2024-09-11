## Tokio의 채널들

Tokio에는 몇가지 방식의 채널이 있고, 각각 다른 용도로 쓰인다.

* mspc: 멀티 프로듀서, 단일 컨슈머 채널. 여러 값이 보내질 수 있다.
* oneshot: 단일 프로듀서, 단일 컨슈머 채널. 딱 하나의 값만 보낸다.
* broadcast: 멀티 프로듀서, 멀티 컨슈머. 여러 값을 보낼 수 있고, 각각의 수신자가 모든 값을 본다.
* watch: 멀티 프로듀서, 멀티 컨슈머. 여러 값을 보낼 수 있지만, 예전 값이 남아있지는 않는다. 수신자는 가장 최근 값만 볼 수 있다.

## 메시지 타입 정의

메시지 전달 방식을 쓸 때의 대부분, 메시지를 수신하는 태스크는 하나 이상의 커맨드를 처리한다. 여기서 우리의 태스크는 `GET`과 `SET`커맨드를 처리할 것이다. 

```rust
use bytes::Bytes;

#[derive(Debug)]
enum Command {
    Get {
        key: String,
    },
    Set {
        key: String,
        val: Bytes,
    }
}
```

## 채널 생성

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    // 최대 32개 용량을 보유한 새 채널 생성
    let (tx, mut rx) = mpsc::channel(32);

    // ... 이하 코드
}
```

여러 태스크에서 메시지를 보내려면 `Sender`를 클론해서 쓴다.


```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(32);
    let tx2 = tx.clone();

    tokio::spawn(async move {
        tx.send("sending from first handle").await.unwrap();
    });

    tokio::spawn(async move {
        tx2.send("sending from second handle").await.unwrap();
    });

    while let Some(message) = rx.recv().await {
        println!("GOT = {}", message);
    }
}
```

두 메시지 모두 한 `Receiver` 핸들에 보냈다. `mpsc` 채널 하나의 수신자를 클론할 수 없다. 

각 `Sender`가 범위를 벗어나거나 어떤 이유로든 드롭되면 더이상 그 채널에 메시지를 보낼 수 없게 된다. 그러면 `Receiver`의 `recv` 호출은 `None`을 반환하게 되고, 이는 모든 송신자가 떠났고, 채널이 닫혔다는 의미이다.


## 관리 태스크를 스폰하기

```rust
use mini_redis::client;
// `move` 키워드를 써서 `rx`의 소유권을 태스크로 넘긴다.
let manager = tokio::spawn(async move {
    // 서버에 연결
    let mut client = client::connect("127.0.0.1:6379").await.unwrap();

    // 메시지 수신 시작
    while let Some(cmd) = rx.recv().await {
        use Command::*;

        match cmd {
            Get { key } => {
                client.get(&key).await;
            }
            Set { key, val } => {
                client.set(&key, val).await;
            }
        }
    }
});
```

이제 태스크를 스폰해서 명령어를 보내보자

```rust
// The `Sender` handles are moved into the tasks. As there are two
// tasks, we need a second `Sender`.
let tx2 = tx.clone();

// Spawn two tasks, one gets a key, the other sets a key
let t1 = tokio::spawn(async move {
    let cmd = Command::Get {
        key: "foo".to_string(),
    };

    tx.send(cmd).await.unwrap();
});

let t2 = tokio::spawn(async move {
    let cmd = Command::Set {
        key: "foo".to_string(),
        val: "bar".into(),
    };

    tx2.send(cmd).await.unwrap();
});
```

`main` 함수 아래쪽에 `.await` 로 핸들을 조인(join)해서 프로세스가 종료되기 전에 모든 커맨드가 끝나도록 하자.

```rust
t1.await.unwrap();
t2.await.unwrap();
manager.await.unwrap();
```

## 응답 수신하기

