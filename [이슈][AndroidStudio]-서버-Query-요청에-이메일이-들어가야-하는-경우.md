### 오류 내용
- Query 요청 시 url 특수 문자가 변경된다.
  - @로 입력한 내용이 %40으로 변경됨

### 해결
- APIService에서 Query의 encoded parameter로 true를 주어 해결

### 검색 키워드
- query url 특수문자
- retrofit query url 특수문자

