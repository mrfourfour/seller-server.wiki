## **POST**

> ### 상품관리
#### `/api/prduct/save ` - 상품등록
* **PK(S)** - "Product"
* **id(S)** - UUID
* **name(S)** - "상품이름"
* **info(S)** - "상품 설명"
* **price(N)** - 가격
* **image(S)** - url
* **date(S)** - Date()
* **category(S)** - 대분류
* **sub-category(S)** - 중분류
* **reviews(L)** - 리뷰
* **seller_id(S)** - 판매자ID
* **price(N)** - 가격
* **area(S)** - 지역
<hr>

## GET

> ### 상품관리

#### `/api/prduct/{seller}` - 판매자ID별로 상품 정렬(로그인 시)
#### `/api/prduct/{category}/{sub_category}` - 카테고리별 정렬
<hr>

> ### 주문관리

### /api/ticket/{seller} 
### /api/ticket/{status}
### /api/ticket/{user} 
<hr>

> ### 리뷰관리


> ### QnA
 

<hr>



