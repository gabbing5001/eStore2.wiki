![viewProduct](https://user-images.githubusercontent.com/49227531/55463398-eb267e00-5633-11e9-9ccb-5fa7d1d7d7b0.PNG)
![viewProduct2](https://user-images.githubusercontent.com/49227531/55463402-ebbf1480-5633-11e9-946a-43e130982ae2.PNG)
![productInfoIcon](https://user-images.githubusercontent.com/49227531/55463404-ebbf1480-5633-11e9-8972-9e6fcd924db0.PNG)

poduct.jsp 파일에 
info 아이콘을 추가해준다. 

ProductController.java에서
프로덕트의 정보를 가져와 모델로 맵핑해서 viewProduct로 넘겨준다. 

ProductService에서 정보용 프로덕트를 하나 만들어 
DAO로 넘겨준다.
실질적으로 dao에서 레코드로 넘어온 것을 맵핑하는 것이다. 

마지막으로 view폴더에
viewProduct.jsp파일을 만들어 꾸며주면 된다. 
여기서 이름과 설명은 이미 저장된 db에서 가져올 수 있다.
사진은 만들어서 저장해둔 이미지 폴더에서 상품과 이름이 같은 아이를 가지고 온다.
원래는 이렇게 사진을 가져오면 안된다고 한다.  