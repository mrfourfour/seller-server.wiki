## **POST**

> ### 상품관리
### `/api/prduct/save ` - 상품등록
* **PK(S)** - "Product"
* **id(S)** - **UUID (Set Server Side)**
* **name(S)** - "상품이름"
* **info(S)** - "상품 설명"
* **price(N)** - 가격
* **image(S)** - url
* **date(S)** - **LocalDateTime.now() (Set Server Side)**
* **category(S)** - 대분류
* **sub-category(S)** - 중분류
* **options(L[M])** - 옵션(**id**, 수량 , 시작일시 등) **(Set Server Side)**
* **reviews(L[M])** - 리뷰(평점, 유저ID) **(Set Server Side)**
* **seller_id(S)** - 판매자ID
* **price(N)** - 가격
* **area(S)** - 지역

> ### 주문관리

### `/api/ticket/status` - QR코드승인

<hr>

## GET

> ### 상품관리
ex) LSI('seller_index')-> Query('seller_id =: seller") 
### `/api/prduct ` - 해당 판매자 상품 출력 (로그인 시)
### `/api/prduct/category/{category}` - 카테고리별 정렬(GSI , LSI)
<hr>

> ### 주문관리

### `/api/ticket/product_id/{product_id}`  - 해당 판매자에게 들어온 주문만 출력(상품별로)
### `/api/ticket/product_name/{productName}` - 상품명 별로 나눔 
### `/api/ticket/user/{user}`  -  유저 검색용
<hr>

> ### 리뷰관리


> ### QnA
 

<hr>



