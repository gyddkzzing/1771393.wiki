# Homework #3

## Spring Boot를 활용하여 Product에 대한 CRUD 메소드를 제공하는 REST API를 구현하라.
### Database 이름: helloProductDB-1771393 
### product Table 이름: product_table
 ![1](https://user-images.githubusercontent.com/67140400/85868661-93aa9a00-b805-11ea-8a59-d247e71e6fab.jpg)

### data.sql를 이용하여 미리 10개 이상의 Product 생성
 ![2](https://user-images.githubusercontent.com/67140400/85868662-94433080-b805-11ea-806f-753609612b5c.jpg)

### Postman을 활용하여 API 요청 및 응답 메시지를 보일 것
### 1)	Main URL: http://localhost:9090/api/v1/
 ![3](https://user-images.githubusercontent.com/67140400/85868670-973e2100-b805-11ea-9f45-69d024b58906.jpg)
 
### 2-1) API method - Create/Add(POST): create new product
 ![4](https://user-images.githubusercontent.com/67140400/85868672-97d6b780-b805-11ea-8065-0cd5f815ef1f.jpg)

### 2-2) Get full list of products: http://localhost: 9090/api/v1/products
 ![5](https://user-images.githubusercontent.com/67140400/85868675-986f4e00-b805-11ea-9635-5e42212dcfd9.jpg)


### Get details of products with id=N: http://localhost:9090/api/v1/products/{id}
### 6 검색
 ![6](https://user-images.githubusercontent.com/67140400/85868678-9907e480-b805-11ea-9bfa-eb883b50dbd6.jpg)

### Fetch all products of a category:  http://localhost:9090/api/v1/products/category/{category} 
![7](https://user-images.githubusercontent.com/67140400/85868682-9a391180-b805-11ea-8978-d7c39cccdbaf.jpg)

### Update (PUT): modify values of product with id=N
### PUT 하기 전 GET을 통해 id=3 확인
![8](https://user-images.githubusercontent.com/67140400/85868685-9b6a3e80-b805-11ea-9be2-e182c6db44d7.jpg)
 
### PUT으로 id=3의 “description” 변경 
 
![9](https://user-images.githubusercontent.com/67140400/85868688-9c02d500-b805-11ea-8af9-9fe6ff2a307c.jpg)


### GET을 통해 변경된 걸 확인
![10](https://user-images.githubusercontent.com/67140400/85868693-9c9b6b80-b805-11ea-980d-db5b05a1040f.jpg)
 
### Delete (DELETE): delete product with id=N
### Id=7인 항목 삭제 
![11](https://user-images.githubusercontent.com/67140400/85868696-9dcc9880-b805-11ea-8472-d48e10447e05.jpg)
 
### Id=7인 항목 조회하면 Error 404가 뜸
 ![12](https://user-images.githubusercontent.com/67140400/85868697-9dcc9880-b805-11ea-9e01-4b36ca904e59.jpg)

### 전체 항목 GET
![13](https://user-images.githubusercontent.com/67140400/85868699-9e652f00-b805-11ea-9a11-08da8b48fde7.jpg)

## 3) Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라.

![14](https://user-images.githubusercontent.com/67140400/85868701-9efdc580-b805-11ea-8be2-78072a564fa8.jpg)
![15](https://user-images.githubusercontent.com/67140400/85868705-a02ef280-b805-11ea-9b30-f55d6db28361.jpg)
![16](https://user-images.githubusercontent.com/67140400/85868709-a1601f80-b805-11ea-80e7-3846d64b172f.jpg)
![17](https://user-images.githubusercontent.com/67140400/85868714-a1f8b600-b805-11ea-8632-f6b5dba697ba.jpg)
![18](https://user-images.githubusercontent.com/67140400/85868716-a329e300-b805-11ea-97cb-c20b1c8e1119.jpg)
![19](https://user-images.githubusercontent.com/67140400/85868640-8beaf580-b805-11ea-9967-8686bf7e8fec.jpg)
![20](https://user-images.githubusercontent.com/67140400/85868646-8db4b900-b805-11ea-81cc-4de246344901.jpg)
![21](https://user-images.githubusercontent.com/67140400/85868653-90afa980-b805-11ea-8d2d-d13207b17a5d.jpg)
![22](https://user-images.githubusercontent.com/67140400/85868658-92796d00-b805-11ea-9c2b-ef8732ba1222.jpg)
  
 

 
 
 
 
 
