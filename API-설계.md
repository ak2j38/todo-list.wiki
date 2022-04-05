## GET
### 1. 카드 목록 조회
  - URL : `/cards?cardStatus=TODO`
    - `cardStatus` 값으로는 현재 `TODO, ONGOING, DONE` 3가지 가능
  - JSON Response 예시
```json
{
  "count": 3,
  "cards": [
    {
      "userId": "todoUser1",
      "title": "해야 할 일 제목 11",
      "contents": "뭘 해야 할까11?",
      "cardStatus": {
        "name": "해야 할 일"
      }
    },
    {
      "userId": "todoUser2",
      "title": "해야 할 일 제목 22",
      "contents": "뭘 해야 할까 22?",
      "cardStatus": {
        "name": "해야 할 일"
      }
    },
    {
      "userId": "todoUser3",
      "title": "해야 할 일 제목 33",
      "contents": "뭘 해야 할까 33?",
      "cardStatus": {
        "name": "해야 할 일"
      }
    }
  ]
}
```
### 2. 활동기록 목록 조회
  - URL : `/histories`
  - JSON Response 예시
```json
{
  "count": 4,
  "histories": [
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
}
```

- - -

## POST
### 1. 카드 등록 
  - URL : `/cards`
  - JSON Request 예시
```json
{
  "CardRegistrationRequest": {
    "title": "카드 제목",
    "contents": "카드 내용",
    "cardStatus": "TODO"
  }
}
```

### 2. 회원 등록
  - URL : `/users`
  - JSON Request 예시
```json
{
  "UserRegistrationRequest": {
    "userId": "사용자 아이디",
    "password": "비밀번호"
  }
}
```
- - -

## PATCH
### 1. 카드 수정 
  - URL : `/cards`
  - JSON Request 예시
```json
{
  "CardUpdateRequest": {
    "id": "1",
    "title": "수정 제목",
    "contents": "수정 내용"
  }
}
```

### 2. 카드 이동
  - URL : `/cards/{new-status}`
    - new-status 값으로는 현재 TODO, ONGOING, DONE 3가지 가능
  - JSON Request 예시
```json
{
  "CardMoveRequest": {
    "id": "1"
  }
}
```
- - -

## DELETE
### 카드 삭제
  - URL : `/cards`
  - JSON Request 예시
```json
{
  "CardDeleteRequest": {
    "id": "1"
  }
}
```
