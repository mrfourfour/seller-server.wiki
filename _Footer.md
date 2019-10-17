### /user/info
* **PK(S)** - "Users"
* **id(S)** - uuid.v1(time-base) hash/ v4(random)
* **email(S)** - eamil
* **pws(S)** - password

<hr>

### /admin/info
* **PK(S)** - "Admins"
* **id(S)** - uuid.v1()
* **email(S)** - eamil
* **pws(S)** - password
* **company(S)** - 소속(회사이름)

<hr>

### /prduct
* **PK(S)** - "Product"
* **id(S)** - uuid.v1()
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
