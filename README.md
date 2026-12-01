# WebMarkt — 원룸 관리 시스템

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![JSP](https://img.shields.io/badge/View-JSP%20%2F%20Servlet%204.0-FF6F00)
![Tomcat](https://img.shields.io/badge/Server-Apache%20Tomcat%209-F8DC75?logo=apachetomcat&logoColor=black)
![MySQL](https://img.shields.io/badge/DB-MySQL%208-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/UI-Bootstrap%205.1.3-7952B3?logo=bootstrap&logoColor=white)
![Eclipse](https://img.shields.io/badge/IDE-Eclipse%20Dynamic%20Web%20Project-2C2255?logo=eclipseide&logoColor=white)

웹프로그래밍 기말 프로젝트로 만든 원룸 관리 웹 애플리케이션입니다. 임대인은 호실과 세입자 정보를 조회하고,
이용자는 회원가입·로그인 후 방 목록에서 상세 정보를 확인하며, 고객센터 게시판에 문의를 남깁니다.
화면은 JSP, 데이터는 Java 클래스(DAO/DTO)와 MySQL 테이블로 나뉘어 있고, Apache Tomcat 9 위에서 실행됩니다.
스타일은 Bootstrap 5 기반 Start Bootstrap "Freelancer" 테마를 사용했습니다.

| 항목 | 내용 |
| --- | --- |
| 저장소 | `GeonHyoKim/-WebProgramming` (웹 애플리케이션 폴더 `WebMarkt`) |
| 구성 | Eclipse Dynamic Web Project (Servlet 4.0) · Java 17 · Tomcat 9 · MySQL 8 |
| 프로젝트 기간 | 2022년 12월 (발표 자료 작성일 2022-12-15, 최종 커밋 2022-12-16) |
| 발표 자료 | `웹프로그래밍+기말+프로젝트.pdf` (26장), `웹프로그래밍+기말+프로젝트.pptx` (26장) |

---

## 목차

1. [화면 흐름](#화면-흐름)
2. [페이지 목록](#페이지-목록)
3. [기능 구현 상태](#기능-구현-상태)
4. [데이터베이스](#데이터베이스)
5. [기술 스택](#기술-스택)
6. [프로젝트 구조](#프로젝트-구조)
7. [실행 방법](#실행-방법)
8. [구현 메모와 제한 사항](#구현-메모와-제한-사항)
9. [발표 자료](#발표-자료)

---

## 화면 흐름

```text
1_로그인.jsp ──(로그인 성공)──▶ products.jsp ──▶ product.jsp?id=<방 이름>
     │                                │
     │                                └──(공인중개사·분류·거주자 번호 확인)
     │
     ├──(회원가입)──▶ insertForm.jsp ──▶ insertPro.jsp ──(member INSERT)──▶ 1_로그인.jsp
     │
     └──(고객센터)──▶ bbs.jsp ──(글쓰기)──▶ write.jsp ──▶ writeAction.jsp ──(BBS INSERT)──▶ bbs.jsp

1_상세정보.jsp?name=<호실>   # HomeRepository에서 호실명으로 조회 (메뉴에서 직접 연결되지는 않음)
```

- 로그인에 성공하면 `products.jsp`로 이동하고, 실패하면 `alert`과 함께 이전 화면으로 돌아갑니다.
- 회원가입 정보는 `member` 테이블에 저장된 뒤 로그인 화면으로 넘어갑니다.
- 방 목록과 상세 정보는 DB가 아니라 Java 클래스의 인메모리 목록에서 읽습니다.

---

## 페이지 목록

| 페이지 | 역할 | 데이터 |
| --- | --- | --- |
| `1_로그인.jsp` | 로그인 폼(아이디·비밀번호), `고객센터`·`회원가입` 링크 | — |
| `1_로그인pro.jsp` | `UserDao.login()` 결과로 분기 (성공 → `products.jsp`) | `member` |
| `insertForm.jsp` | 회원가입 입력 폼(아이디·비밀번호·이름·휴대폰·생년월일·성별) | — |
| `insertPro.jsp` | 입력값을 `member` 테이블에 INSERT 후 로그인 화면으로 이동 | `member` |
| `products.jsp` | 방 목록 — 이미지, 방 이름, `상세정보` 링크 | `ProductRepository` (인메모리, 3건) |
| `product.jsp?id=` | 세입자 상세 — 사진, 거주자, 주소, 공인중개사, 분류, 거주자 번호 | `ProductRepository` |
| `1_상세정보.jsp?name=` | 호실 상세 — 세입자, 공인중개사, `청소 업체 연락` 버튼 | `HomeRepository` (인메모리, 3건) |
| `1_메뉴.jsp` | 환전(충전) 신청 폼 — 은행 선택, 계좌, 환전자명, 금액 | — (제출 버튼 `disabled`) |
| `bbs.jsp` | 고객센터 문의 목록 표(번호·제목·작성자·작성일) | `BBS` (현재 샘플 행 1개 출력) |
| `write.jsp` | 문의 작성 폼(제목·작성자·내용) | — |
| `writeAction.jsp` | `BbsDAO.write()`로 글 등록 후 `bbs.jsp`로 이동 | `BBS` |
| `wirteAction.jsp` | `writeAction.jsp`와 같은 동작을 하는 파일명 오타본(세션 `userID` 사용) | `BBS` |

자원은 `css/styles.css`(Bootstrap 5 + Freelancer 테마), `js/scripts.js`(테마 스크립트),
`resource/images/`(방 사진 6장), `resource/js/`(입력 검증 스크립트 2개), `resource/sql/`(스키마·샘플 SQL)로 나뉩니다.

---

## 기능 구현 상태

| 기능 | 상태 | 근거 |
| --- | --- | --- |
| 회원가입 → DB 저장 | 구현 | `insertForm.jsp` → `insertPro.jsp`가 `member` 테이블에 INSERT |
| 로그인 검증 | 구현 | `UserDao.login()`이 `member`의 비밀번호와 비교해 1/0/-1/-2 반환 |
| 방 목록 조회 | 구현 | `products.jsp`가 `ProductRepository.getAllProducts()`를 반복 출력 |
| 세입자·호실 상세 조회 | 구현 | `product.jsp`, `1_상세정보.jsp`가 저장소 클래스에서 단건 조회 |
| 문의 글 등록 | 부분 구현 | `writeAction.jsp` → `BbsDAO.write()`까지 연결되지만 파라미터 설정 오류로 내용이 저장되지 않음 |
| 문의 글 목록 조회 | 미완 | `bbs.jsp`가 DB 조회 없이 샘플 행 1개를 출력, `BbsDAO.getNext()` 호출부 없음 |
| 문의 글 수정·삭제 | 미구현 | 관련 페이지·메서드 없음 (발표 자료에도 미완으로 표기) |

---

## 데이터베이스

MySQL `GH` 스키마를 사용합니다. 테이블 생성 SQL은 `WebMarkt/src/main/webapp/resource/sql/`에 있습니다.

| 테이블 | 스키마 파일 | 컬럼 |
| --- | --- | --- |
| `member` | `member.sql` | `id`(PK), `passwd`, `name`, `number`, `birth_date`, `sex`, `reg_date`(기본값 현재 시각) |
| `BBS` | `bbs.sql` | `bbsTitle`, `bbsID`(PK), `bbsDate`, `bbsContent` |
| `product` | `product.sql`, `insert.sql` | `p_id`(PK), `p_name`, `p_unitPrice`, `p_description`, `p_category`, `p_manufacturer`, `p_unitsInStock`, `p_condition`, `p_fileName` |

`product` 테이블과 샘플 INSERT는 교재 실습용으로 남아 있고, 화면에서 사용하는 방·세입자 데이터는
`ProductRepository`·`HomeRepository`의 인메모리 목록입니다.

---

## 기술 스택

- **Java 17** (Eclipse 컴파일러 compliance 17), **JSP / Servlet 4.0** (`jst.web` 4.0)
- **Apache Tomcat 9.0** 런타임
- **Eclipse IDE** Dynamic Web Project (Java + Web 개발 환경)
- **MySQL 8**, JDBC 드라이버 `mysql-connector-j-8.0.31.jar`
- **JSP 표준 태그**: `jsp:useBean`, `jsp:setProperty`, `jsp:include`로 DTO·DAO 연결
- **Bootstrap 5.1.3** + Start Bootstrap "Freelancer" 테마 (`css/styles.css`, `js/scripts.js`)
- **jQuery 3.1.1**, **Font Awesome 6** — 게시판 화면(`bbs.jsp`, `write.jsp`)
- **cos.jar** — 파일 업로드 라이브러리, `WEB-INF/lib`에 있으나 현재 코드에서 사용하지 않음

---

## 프로젝트 구조

```text
-WebProgramming/
├── WebMarkt/                          # Eclipse Dynamic Web Project
│   ├── .classpath / .project          # JavaSE-17, Tomcat v9.0, jst.web 4.0
│   ├── .settings/
│   ├── build/classes/                 # 컴파일된 .class (저장소에 함께 커밋됨)
│   └── src/main/
│       ├── java/
│       │   ├── bbs/                   # Bbs.java, BbsDAO.java
│       │   ├── dao/                   # UserDao, ProductRepository, HomeRepository
│       │   └── dto/                   # User, Product, Home
│       └── webapp/
│           ├── 1_로그인.jsp / 1_로그인pro.jsp
│           ├── 1_메뉴.jsp / 1_상세정보.jsp
│           ├── insertForm.jsp / insertPro.jsp
│           ├── products.jsp / product.jsp
│           ├── bbs.jsp / write.jsp / writeAction.jsp / wirteAction.jsp
│           ├── css/styles.css
│           ├── js/scripts.js
│           ├── resource/
│           │   ├── images/            # 방 사진 6장
│           │   ├── js/                # validation.js, book_validation.js
│           │   └── sql/               # member.sql, bbs.sql, product.sql, insert.sql
│           └── WEB-INF/lib/           # mysql-connector-j-8.0.31.jar, cos.jar
├── WebMarkt.zip                       # WebMarkt/ 폴더와 같은 소스의 압축본
├── 웹프로그래밍+기말+프로젝트.pdf
└── 웹프로그래밍+기말+프로젝트.pptx
```

---

## 실행 방법

1. **DB 준비** — MySQL에 `GH` 스키마를 만들고 `resource/sql/member.sql`, `resource/sql/bbs.sql`로 테이블을 생성합니다.
2. **DB 접속 정보 수정** — 아래 세 곳의 URL·계정·비밀번호를 실행 환경 값으로 바꿉니다.
   - `src/main/java/dao/UserDao.java`
   - `src/main/java/bbs/BbsDAO.java`
   - `src/main/webapp/insertPro.jsp`
3. **프로젝트 가져오기** — Eclipse에서 `File > Import > General > Existing Projects into Workspace`로 `WebMarkt` 폴더를 추가합니다.
   (압축 파일이 아니라 폴더를 가져옵니다.)
4. **서버 연결** — `Servers` 뷰에서 Apache Tomcat 9를 추가하고, 프로젝트를 `Add and Remove`로 올린 뒤 서버를 시작합니다.
5. **접속** — `http://localhost:8080/WebMarkt/1_로그인.jsp` (context root: `WebMarkt`)

한글 파일명은 브라우저에서 URL 인코딩된 형태(`1_%EB%A1%9C%EA%B7%B8%EC%9D%B8.jsp`)로 표시됩니다.
페이지 파일마다 `pageEncoding`이 `EUC-KR`과 `UTF-8`로 섞여 있으므로, Eclipse 워크스페이스 인코딩과
무관하게 파일별 인코딩이 유지되는지 확인해야 한글이 깨지지 않습니다.

---

## 구현 메모와 제한 사항

- **DB 접속 정보가 소스에 하드코딩되어 있습니다.** `UserDao`, `BbsDAO`, `insertPro.jsp`에 URL·계정·비밀번호가
  그대로 들어 있어 실행 전에 각각 수정해야 합니다. 계정 정보는 코드가 아니라 환경 변수나 설정 파일로 빼는 편이 안전합니다.
- **`BbsDAO.write()`가 내용을 저장하지 못합니다.** `INSERT INTO BBS VALUES(?, ?, ?, ?)`에 4번 파라미터를
  `bbsContent`로 설정한 뒤 `1`로 다시 덮어써서, `bbsContent` 자리에 정수가 들어갑니다.
- **`wirteAction.jsp`가 `writeAction.jsp`와 중복입니다.** 파일명 오타로 생긴 사본이며, 작성자를 세션 `userID`에서
  가져오는 버전이 함께 남아 있습니다. `write.jsp`는 `writeAction.jsp`를 호출합니다.
- **`bbs.jsp`는 DB를 읽지 않습니다.** 표에 샘플 행 하나(`안녕하세요`)가 하드코딩되어 있고,
  `BbsDAO.getNext()`는 호출부가 없어 글 번호가 자동 증가하지 않습니다.
- **없는 파일을 참조하는 화면이 있습니다.** `product.jsp`, `1_상세정보.jsp`는 `menu.jsp`를 `include`하지만
  해당 파일이 없어 상단 메뉴 자리에 아무것도 나오지 않습니다. `bbs.jsp`·`write.jsp`가 참조하는
  `css/bootstrap.css`, `css/custom.css`, `js/bootstrap.js`와 `insertForm.jsp`의 `../css/style.css`도 저장소에 없습니다.
- **`1_메뉴.jsp`는 원룸 관리 흐름과 연결되어 있지 않습니다.** 환전(충전) 신청 폼이며, 다른 화면에서 링크되지 않고
  제출 버튼도 `disabled` 상태입니다.
- **로그인 결과 분기가 DAO 반환값과 뒤바뀌어 있습니다.** `UserDao`는 `-1`을 아이디 없음, `-2`를 DB 오류로 반환하는데
  `1_로그인pro.jsp`는 `-2`를 "존재하지 않는 아이디", `-1`을 "데이터베이스 오류"로 처리합니다.
- **로그인 여부를 검사하는 화면이 없습니다.** `products.jsp`·`bbs.jsp`·`write.jsp`는 세션 확인 없이 URL로 바로
  열립니다. `wirteAction.jsp`만 세션 `userID`를 확인하지만, 이동 대상으로 지정한 `login.jsp`가 저장소에 없습니다.
- **회원가입 폼의 가입일자 입력칸은 사용되지 않습니다.** `insertPro.jsp`는 폼의 `reg_date`를 읽지 않고
  서버 현재 시각(`Timestamp`)을 저장합니다.
- **비밀번호를 평문으로 저장·비교합니다.** `member.passwd`에 입력값을 그대로 넣고 로그인 시 문자열 비교만 합니다.
- **방·세입자 데이터가 메모리에 있습니다.** `ProductRepository`, `HomeRepository`가 생성자에서 3건씩 만들어 들고 있어
  서버를 다시 시작하면 입력한 내용이 사라지고, 등록·수정 화면은 없습니다.

---

## 발표 자료

- [웹프로그래밍 기말 프로젝트.pdf](./웹프로그래밍+기말+프로젝트.pdf) — 26장
- [웹프로그래밍 기말 프로젝트.pptx](./웹프로그래밍+기말+프로젝트.pptx) — 26장

발표 자료에는 기획 배경, 일자별 개발 계획, 메뉴 구조, 화면 목록, UI 및 기능 정의, 느낀 점이 정리되어 있습니다.
