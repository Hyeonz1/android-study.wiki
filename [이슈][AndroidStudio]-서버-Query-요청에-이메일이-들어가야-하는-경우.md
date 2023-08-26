### 오류 내용 및 원인
- Query 요청 시 url 특수 문자가 변경된다.
  - @로 입력한 내용이 %40으로 변경됨
<p align="center"><img src="https://github.com/JNU-econovation/Dotoring_AOS/assets/114472483/e84816d3-6d33-4d63-9893-405a65df5cf1" height="100%" width="100%">
</p>
- url에서 일부 특수문자가 예악어의 역할을 하기 때문이다.

### 해결
- APIService에서 Query의 encoded parameter값에 true를 주어 해결

<p align="center">
  <img src="https://github.com/JNU-econovation/Dotoring_AOS/assets/114472483/69238874-cc78-45b0-8478-cb956668e62d" height="50%" width="50%">
</p>
<p align="center">
  <img src="https://github.com/JNU-econovation/Dotoring_AOS/assets/114472483/e0a2f383-6977-4fd6-9fd1-79d2bd1d93a9" height="100%" width="100%">
</p>



### 검색 키워드
- **특수문자 url 인코딩**
- query url 특수문자
- retrofit query url 특수문자
