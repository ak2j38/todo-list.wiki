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
        "cardAction": "MOVE",
        "userId": "test1",
        "cardTitle": "카드 제목 1",
        "cardTitleBefore": "카드 제목 1",
        "cardStatus": "TODO",
        "cardStatusBefore": "ONGOING",
        "createdAt": "2022-04-11T10:52:29.248343"
    },
    {
        "cardAction": "UPDATE",
        "userId": "test2",
        "cardTitle": "카드 제목 2",
        "cardTitleBefore": "카드 제목 이전 2",
        "cardStatus": "DONE",
        "cardStatusBefore": "DONE",
        "createdAt": "2022-04-11T10:52:29.24877"
    },
    {
        "cardAction": "DELETE",
        "userId": "test3",
        "cardTitle": "",
        "cardTitleBefore": "카드 제목 이전 3",
        "cardStatus": "UNCLASSIFIED",
        "cardStatusBefore": "ONGOING",
        "createdAt": "2022-04-11T10:52:29.250511"
    },
    {
        "cardAction": "ADD",
        "userId": "test4",
        "cardTitle": "카드 제목 4",
        "cardTitleBefore": "",
        "cardStatus": "ONGOING",
        "cardStatusBefore": "UNCLASSIFIED",
        "createdAt": "2022-04-11T10:52:29.250888"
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