# 책 목록 및 위치 검색

책 검색은 GET 방식의 HTTP 요청을 보내고 JSON 형식의 결과를 반환합니다.

## 요청
+ `http://<server-ip>:<port>/<lib-name>?q=<book-name>`
+ `http://localhost:3000/jbnu?q=언론`

## 결과
```
[
  {
    "title": "영국 언론",
    "author": "김문환",
    "publisher": "커뮤니케이션북스",
    "symbol": "072 김문환ㅇ",
    "canBorrow": true,
    "floor": 2,
    "shelf": 4,
    "pos": 4,
    "dir": 1,
    "col": 2,
    "row": 3,
    "success": true,
    "arAvailable": true
  },
  {
    "title": "언론과 인격권",
    "author": "김재형",
    "publisher": "박영사",
    "symbol": "323.445 김재형ㅇ",
    "canBorrow": true,
    "success": false,
    "arAvailable": false
  }
]
```

+ (string) `title` : 책 제목
+ (string) `author` : 저자
+ (string) `publisher` : 출판사
+ (string) `symbol` : 한국십진분류법 청구기호
+ ~~(bool) `status` : 책의 대출가능 여부~~ **DEPRECATED @ v.1.1.0, USE `canBorrow`**
+ (bool) `canBorrow` : 책의 대출가능 여부
+ (int) `floor` : 책장 위치 (층수)
+ (int) `shelf` : 책장 번호
+ (int) `pos` : 칸 번호 **WILL DEPRECATE @ v.2.x**
+ (int) `dir` : 칸 방향 (1=left, 2=right) **ADDED @ v.1.5.1**
+ (int) `col` : 열 번호 **ADDED @ v.1.5.0**
+ (int) `row` : 행 번호 **ADDED @ v.1.5.0**
+ (bool) `success` : 책 등록 여부 **WILL DEPRECATE @ v.2.x, USE `arAvailable`**
+ (bool) `arAvailable` : 책 등록 여부 (등록된 책만 AR로 볼 수 있음) **ADDED @ v.1.5.0**


