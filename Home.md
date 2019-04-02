우선 products.jsp의 테이블의 각 상품에 상세 버튼을 추가하고 
<td><a href="<c:url  value="/viewProduct/${product.id}" />">
<i class="fa fa-info-circle"></i></a></td>
이를 ProductController클래스에서 매핑을 한 뒤 선택한 상품의 정보를 model에 넣고 제품 상세 페이지인 viewProduct.jsp를 부른다.

      @RequestMapping("/viewProduct/{productId}")
	public String viewProduct(@PathVariable int productId, Model model) {
		System.out.println("여기 들어오냐?");
		Product product = productService.getProductById(productId);
		model.addAttribute("product", product);
		return "viewProduct";
	}

그리고 tiles.xml에 다음과 같이 코드를 추가해주어야 제대로 작동한다.

      <definition name="viewProduct" extends="base">
		<put-attribute name="title"
			value="DetailProduct page" />
		<put-attribute name="body"
			value="/WEB-INF/views/viewProduct.jsp" />
	</definition>

viewProduct.jsp페이지에는 얻어온 product의 이름과 같은 image와 product의 정보를 띄운다.
     <%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
    <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>

    <div class="container-wrapper">
	<div class="container">
		<h2>Product Detail</h2>
		Here is the detail information of the product!!
		<p>제품 상세 정보 페이지입니다~
		<div class="row">
			<div class="col-md-6">
				<c:set var="imageFilename"
					value="/resources/images/${product.name}.jpg" />
				<img src="<c:url value="${imageFilename}" />" alt="image"
					style="width: 80%" />
			</div>
			<div class="col-md-6">
				<h3>${product.name}</h3>
				<p>${product.description}</p>
				<p>
					<b>Manufacturer</b> : ${product.manufacturer}
				</p>
				<p>
					<b>Category</b> : ${product.category}
				</p>
				<p>
				<h3>${product.price}원</h3>
				</p>

			</div>
		</div>
	</div>

**고객의 Product 조회 페이지
![image](https://user-images.githubusercontent.com/35183550/55380504-5cdec900-555b-11e9-9b95-23334e0cb9df.png)

**Product 조회 페이지의 상품 상세 버튼 클릭시 1
![image](https://user-images.githubusercontent.com/35183550/55380520-649e6d80-555b-11e9-93f6-3463e64fe83b.png)

**2
![image](https://user-images.githubusercontent.com/35183550/55380532-6bc57b80-555b-11e9-9936-8448b19b8c07.png)

**3
![image](https://user-images.githubusercontent.com/35183550/55380542-74b64d00-555b-11e9-8967-aaf8e76e78ad.png)

**4
![image](https://user-images.githubusercontent.com/35183550/55380555-7da71e80-555b-11e9-95d7-e1a3f095d1f3.png)

**5
![image](https://user-images.githubusercontent.com/35183550/55380563-84ce2c80-555b-11e9-8818-9855fe01e00f.png)

**6
![image](https://user-images.githubusercontent.com/35183550/55380575-8c8dd100-555b-11e9-8108-d19eef3cb11c.png)

**로그아웃 페이지
![image](https://user-images.githubusercontent.com/35183550/55380587-94e60c00-555b-11e9-81ee-fc7ce60dfe44.png)

**로그인 페이지
![image](https://user-images.githubusercontent.com/35183550/55380596-9c0d1a00-555b-11e9-9d8a-ee649e07f687.png)

**관리자계정으로 로그인 시 AdminPage
![image](https://user-images.githubusercontent.com/35183550/55380617-a92a0900-555b-11e9-9efc-f1e7dc7650d7.png)

**관리자의 상품 편집 화면 AdminPage
![image](https://user-images.githubusercontent.com/35183550/55380628-b34c0780-555b-11e9-9c9f-f694ac6f6536.png)

**상품 update 페이지
![image](https://user-images.githubusercontent.com/35183550/55380640-bfd06000-555b-11e9-9b69-a24e5d45393d.png)

**상품 add 페이지
![image](https://user-images.githubusercontent.com/35183550/55380651-c9f25e80-555b-11e9-9b4b-75289ba98487.png)

