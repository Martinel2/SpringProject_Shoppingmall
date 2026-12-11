# Spring을 활용한 쇼핑몰 웹사이트 기능 구현

Spring을 사용해보면서 Spring이 실제로 어떻게 동작하는지를 눈으로 직접 확인하며 익히기 위한 개인 프로젝트 입니다.



## 사용 화면

로컬 DB에 시연용 계정과 상품, 찜 목록, 주문 데이터를 넣어 실행한 화면입니다. 상품 이미지는 저장소에 포함된 파일을 사용했습니다. 주문 내역은 실제 결제 없이 준비한 시연 데이터입니다.

### 상품 둘러보기

첫 화면에서 상품 이미지와 할인율, 할인된 가격을 확인합니다. 상단 검색창에 상품명을 입력하거나 카테고리에서 원하는 상품을 찾아볼 수 있습니다.

![상품 이미지와 할인 가격이 표시된 쇼핑몰 첫 화면](docs/screenshots/home.png)

### 상품 상세 확인

상품을 열면 판매자와 상품 설명, 가격을 확인할 수 있습니다. 수량을 바꾸면 결제 가격도 함께 바뀌며, 장바구니와 결제 버튼을 이 화면에 두었습니다.

![상품 이미지와 할인 가격, 수량 선택 및 장바구니 버튼이 있는 상세 화면](docs/screenshots/product-detail.png)

### 검색과 정렬

상품명이나 카테고리로 검색하고 할인율, 리뷰 수, 평점, 가격 순으로 정렬합니다. 목록형과 카드형 보기 전환도 넣었습니다.

![축구 유니폼을 검색하고 낮은 가격순으로 정렬한 결과](docs/screenshots/search.png)

### 장바구니

상품 상세에서 선택한 상품을 담고, 장바구니에서 수량을 바꾸거나 삭제할 수 있습니다. 아래는 수량을 1개에서 2개로 늘려 합계가 78,400원으로 바뀐 화면입니다.

![상품 수량과 합계, 쿠폰 적용 및 삭제 버튼](docs/screenshots/cart.png)

### 쿠폰과 찜 목록

회원 등급별로 발급할 쿠폰을 구분하고, 쿠폰함에서 할인율과 유효기간을 보여줍니다. 장바구니에는 상품별 쿠폰 선택 기능을 두었습니다. 찜한 상품은 별도 목록에서 다시 보거나 삭제할 수 있습니다.

![발급된 할인 쿠폰과 유효기간](docs/screenshots/coupons.png)

<details>
<summary>찜한 상품 보기</summary>

![찜한 상품 목록과 삭제 버튼](docs/screenshots/wishlist.png)

</details>

### 주문 내역과 리뷰

조회 기간과 검색어로 주문 내역을 찾습니다. 주문한 상품에 별점과 한 줄 평가, 상세 내용과 사진을 남기는 리뷰 양식도 만들었습니다.

![기간별 주문 내역 조회](docs/screenshots/order-history.png)

<details>
<summary>리뷰 작성 양식 보기</summary>

아래는 시연용 주문의 리뷰를 입력한 상태입니다.

![별점과 평가 내용을 입력하는 리뷰 양식](docs/screenshots/review.png)

</details>

### 판매자 상품 등록과 관리

판매자로 가입하면 상품명과 설명, 가격, 사진, 카테고리를 입력해 등록할 수 있습니다. `내가 올린 상품 보기`에서 판매 중인 상품을 확인하고 가격을 수정하거나 판매를 종료하도록 구성했습니다.

![판매자가 올린 상품과 가격 수정, 판매 종료 버튼](docs/screenshots/seller-products.png)

<details>
<summary>상품 등록 양식 보기</summary>

![상품명과 설명, 가격 및 카테고리를 입력하는 화면](docs/screenshots/product-create.png)

</details>

### 기능 구성

| 구분 | 구현 내용 |
| --- | --- |
| 회원 | Spring Security 로그인, 회원정보 조회, 아이디 찾기, 비밀번호 재설정, 회원 탈퇴 |
| 상품 탐색 | 카테고리·상품명 검색, 정렬, 보기 방식 전환, 상품 상세, 할인 가격, 사용자 정보 기반 추천 |
| 구매 준비 | 수량 선택, 장바구니 추가·수정·삭제, 찜 목록, 등급별 쿠폰 발급·조회·선택 |
| 주문 | Toss 결제 연동 코드, 주문 내역 검색, 주문 상세, 주문 취소·환불 처리 |
| 리뷰 | 구매 상품 리뷰, 사진 첨부, 별점과 리뷰 수 반영 |
| 판매·관리 | 판매자 가입, 상품 등록, 가격 수정, 판매 종료, 관리자 상품 할인율 설정 |

## 버전
- Java 17
- Springboot 3.2.3
- Spring Security 6.3.1.2
- MySQL 8.0
- Toss API 2022.11.16

##  추가해본 기능

### 프론트엔드 (html,css,js만 사용.)
- 카테고리 기능
- get, post를 이용하여 controller와 상호작용하고, 이를 html을 통해 보여주는 코드
- 웹사이트 디자인 및 기타 js의 eventListener를 이용한 click 이벤트

### 백엔드 (Spring 사용) 
- Spring Security를 활용한 로그인 기능
- 회원 탈퇴 기능
- 장바구니 기능
- 카테고리를 통한 상품 검색 기능
- 판매자 상품 등록 기능
- 상품 할인율 적용
- 쿠폰 기능
- 결제 기능(토스 API 사용)
- 찜하기 기능
- 리뷰 작성 기능
- 주문 취소(환불) 기능
- 주문내역 검색 기능
- 상품 별점 기능
- 홈화면에 사용자 정보를 활용한 상품 추천 기능
- 검색결과 정렬 기능

  ### 프로젝트 시 참고한 사이트
- [디자인 플랫폼 사이트](https://www.miricanvas.com/)
- [쇼핑몰 구현 블로그](https://blog.naver.com/psychozandy/222652712340)
- [JSON 데이터 출력](https://chlee21.tistory.com/156)
- [JS 특정 문자 모두 바꾸기(replaceAll)](https://gent.tistory.com/18)
- [CSS 디스플레이](https://www.daleseo.com/css-display-inline-block/)
- [2015 지마켓 ERD](https://www.slideshare.net/slideshow/db-project-gmarket/54873434#47)
- [토스 페이먼츠 API 공식 가이드](https://docs.tosspayments.com/guides/v2/get-started)
- [스프링 시큐리티 구현 관련_1](https://kimchanjung.github.io/programming/2020/07/02/spring-security-02/)
- [스프링 시큐리티 구현 관련_2](https://nahwasa.com/entry/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8-30%EC%9D%B4%EC%83%81-Spring-Security-%EA%B8%B0%EB%B3%B8-%EC%84%B8%ED%8C%85-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0)
- [스프링을 이용한 이메일 인증](https://velog.io/@rnqhstlr2297/Spring%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%9D%B8%EC%A6%9Dfeat.-%EB%84%A4%EC%9D%B4%EB%B2%84)
- [스프링 시큐리티 구현 관련_1](https://kimchanjung.github.io/programming/2020/07/02/spring-security-02/)

- 
  ### 세부적인 프로젝트 진행 일대기
  [velog](https://velog.io/@kkuldangi3/series/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%8F-%EC%9D%BC%EA%B8%B0)

