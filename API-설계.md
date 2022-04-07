## Card 관련

### Card GET

#### 카드 목록 조회

- URL : `/cards?cardStatus=TODO`
  - `cardStatus` 값으로는 현재 `TODO, ONGOING, DONE` 3가지 가능
- JSON Response 예시

```json
[
    {
        "id": 1,
        "userId": "damon",
        "title": "github 공부하기",
        "contents": "add, commit, push 공부",
        "cardStatusName": "해야할 일"
    },
    {
        "id": 2,
        "userId": "ader",
        "title": "공부하기",
        "contents": "뭐든 좀 하기",
        "cardStatusName": "해야할 일"
    },
    {
        "id": 3,
        "userId": "honux",
        "title": "운동하기",
        "contents": "주짓수 하러가기",
        "cardStatusName": "해야할 일"
    }
]
```

### Card POST

#### 카드 생성

- URL : `/cards`
- JSON Request 예시

```json
{
    "title": "todo title",
    "contents": "todo contents",
    "cardStatus": "TODO"
}
```

- JSON Response 예시

```json
{
    "id": 1,
    "userId": "damon",
    "title": "github 공부하기",
    "contents": "add, commit, push 공부",
    "cardStatusName": "해야할 일"
}
```

### Card PUT

#### 카드 수정

- URL : `/cards`
- JSON Request 예시

```json
{
    "id": 2,
    "title": "modified title example",
    "contents": "modified contents example"
}
```

- JSON Response 예시

```json
{
    "id": 2,
    "userId": "ader",
    "title": "공부하기",
    "contents": "뭐든 좀 하기",
    "cardStatusName": "해야할 일"
}
```

### Card PATCH

#### 카드 이동

- URL : `/cards`
  - new-status 값으로는 현재 TODO, ONGOING, DONE 3가지 가능
- JSON Request 예시

```json
{
    "id": 3
    "newStatus": TODO
}
```

- JSON Response 예시

```json
{
    "id": 3,
    "userId": "honux",
    "title": "운동하기",
    "contents": "주짓수 하러가기",
    "cardStatusName": "해야할 일"
}
```

### Card DELETE

#### 카드 삭제

- URL : `/cards`
- JSON Request 예시

```json
{
  "CardDeleteRequest": {
    "id": "1"
  }
}
```

- - -

## History 관련

### History GET

#### 활동기록 목록 조회

- URL : `/histories`
- JSON Response 예시

```json
[
    {
      "cardAction": "UPDATE",
      "userId": "user1",
      "cardTitle": "제목 수정 후",
      "cardTitleBefore": "제목 수정 전",
      "cardStatusBefore": "",
      "cardStatus": "TODO",
      "createdAt": "2022-04-08T21:34:55"
    },
    {
      "cardAction": "ADD",
      "userId": "user1",
      "cardTitle": "제목",
      "cardTitleBefore": "",
      "cardStatusBefore": "",
      "cardStatus": "",
      "createdAt": "2022-04-08T21:34:55"
    },
    {
      "cardAction": "MOVE",
      "userId": "user1",
      "cardTitle": "제목",
      "cardTitleBefore": "",
      "cardStatusBefore": "DONE",
      "cardStatus": "TODO",
      "createdAt": "2022-04-08T21:34:55"
    },
    {
      "cardAction": "DELETE",
      "userId": "user1",
      "cardTitle": "제목",
      "cardTitleBefore": "",
      "cardStatusBefore": "",
      "cardStatus": "TODO",
      "createdAt": "2022-04-08T21:34:55"
    }
]
```

- - -

## User 관련

### User POST

#### 회원 등록

- URL : `/users`
- JSON Request 예시

```json
{
    "userId": "사용자 아이디",
    "password": "비밀번호"
}
```

- JSON Response 예시
  - 추후 업데이트

- - -