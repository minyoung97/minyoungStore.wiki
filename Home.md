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