
* 첨부된 소스코드에서 수정한 것: (1) CustomerService.java
* 추가로 작성한 코드: (2) registerForm.jsp, (3) DoRegister.java,  (4) registerSuccess.jsp





**(1) CustomerService.java**

id, password, name, gender, email을 인자로 받아 Customer를 리턴하는 register함수 작성.

인자로 받은 값들을 프로퍼티로 갖는 customer 객체를 생성 -> addCustomer함수를 이용해 객체를 등록 -> 객체를 리턴





**(2) registerForm.jsp**

form태그로 client에게 정보를 입력받음. post method 사용.

id, password, name, gender, email을 각각 입력받고 submit 버튼으로 데이터 전송.
데이터는 doRegister로 넘어간다.





**(3) DoRegister.java**

@WebServlet("/doRegister") // Annotation 형식 사용

doPost method override 

getParameter함수를 이용해 해당하는 파라미터 값을 받아온 후 그 값을 register(CustomerService.java에 작성한 함수)의 인자로 넘김 -> setAttribute() 함수를 이용해 customer를 request에 저장 -> 마지막에 registerSuccess.jsp로 포워딩






**(4) registerSuccess.jsp**

customer 객체의 모든 프로퍼티가 넘어옴. 

${id.property}와 li태그를 이용해 차례로 값을 출력.





* 실행 화면
![1](https://user-images.githubusercontent.com/55376172/93989552-01467200-fdc5-11ea-9206-e7faeaad0fd5.PNG)

![2](https://user-images.githubusercontent.com/55376172/93989571-06a3bc80-fdc5-11ea-9c56-7c6617be50ce.PNG)

![3](https://user-images.githubusercontent.com/55376172/93989595-0e636100-fdc5-11ea-8285-c09538838aab.PNG)
