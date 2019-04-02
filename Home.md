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




![](![image](https://user-images.githubusercontent.com/35183550/55380063-ff964800-5559-11e9-99d6-1b8bc7ba764a.png))