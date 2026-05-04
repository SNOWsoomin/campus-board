## 3. 설계
### 3-1. 유스케이스 다이어그램
![image](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2Fbmhfdg%2FdJMcaarEDUu%2FAAAAAAAAAAAAAAAAAAAAAEzelBBi1Yin2n4F1kTF5ok6qPAggk-VeHVKSjdB0ZGf%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1780239599%26allow_ip%3D%26allow_referer%3D%26signature%3DPNxs%252BUoELh4wc%252FJ01D278ozf6%252B8%253D)

### 3-2. Actor 정의
- 학생 : 시스템의 주요 사용자. 공지사항을 확인하고 커뮤니티 활동을 수행합니다. 
- 대학 홈페이지 : 공지사항 데이터의 원천 소스, 시스템이 공지사항 데이터를 크롤링해오는 대상입니다. 

### 3-3. 유스케이스 명세서
#### 1) 회원 관리 및 인증
|기능|설명|비고|
|------|---|---|
|회원가입|학생 Actor가 시스템 이용을 위해 계정을 생성합니다.||
|로그인/로그아웃|가입된 정보로 세션을 생성하거나 종료합니다.|커뮤니티 기능 및 마이페이지 기능 이용 시 필수|

#### 2) 공지사항 서비스
|기능|설명|비고|
|------|---|---|
|공지사항 데이터 크롤링|대학 홈페이지 Actor로부터 최신 공지사항 데이터를 자동으로 수집합니다.||
|새 공지사항 알림|크롤링된 신규 데이터를 바탕으로 학생에게 알림을 전송합니다.||
|공지사항 확인|수집된 공지사항 목록 및 상세 내용을 확인합니다.|로그인 필수|

#### 3) 커뮤니티 기능
|기능|설명|비고|
|------|---|---|
|글 작성|전공 게시판, 학년 게시판에 새로운 게시글을 작성합니다.|로그인 필수|
|파일 첨부|글 작성 시 필요한 파일을 선택하여 업로드합니다.|글 작성 시 선택적 기능|
|댓글 작성|게시글에 대한 의견이나 답글을 작성합니다.|로그인 필수|
|글 확인|다른 사용자가 작성한 게시글을 열람합니다.||

#### 4) 마이 페이지 기능
|기능|설명|비고|
|------|---|---|
|마이페이지 확인|본인이 작성한 글, 댓글 목록 등을 확인합니다.|로그인 필수|

### 와이어 프레임
![image](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FlYvxR%2FdJMcab488N5%2FAAAAAAAAAAAAAAAAAAAAAKW9-9QPDquwR2QHAF_S5CmZHdZOPI62RscKHd_dq8de%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1780239599%26allow_ip%3D%26allow_referer%3D%26signature%3D7IngNESkrQb0v2R%252ByFAts27F6q8%253D)

## 4. 구현
|항목|내용|
|------|---|
|개발 언어|React, NodeJS|
|사용 툴|Figma|
|IDE|Visual Studio Code|

### 구현 화면
[프론트엔드 구현 영상](https://youtu.be/dEjbzliAZzo)
