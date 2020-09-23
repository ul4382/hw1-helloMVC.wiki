# hw1-helloMVC

## controller
### DoLogin.java
id와 password 값을 getParameter로 받음
로그인이 실패하면 loginFail, 로그인이 성공하면 loginSuccess
### Doregister.java
id, password, name, gender, email 값을 받아 null이면 error, 성공하면 registerSuccess
### Home.java
login하거나 register할 수 있음

## model
### Customer.java
id, password, name, gender, email에 대한 정보를 가지고 있음

## service
### CustomerService.java
id, password에 맞는 이용자를 확인

## view
### error.jsp
회원가입을 실패했을 때 화면
### loginFail.jsp
로그인을 실패했을 때 화면 
### loginForm.jsp
login 화면
id, password를 입력할 수 있음
### loginSuccess.jsp
로그인을 성공했을 때 화면
사용자의 이름과 성공했다는 문구가 나옴
### registerForm.jsp
회원가입 화면
id, password, name, gender, email 입력
### registerSuccess.jsp
회원가입 성공했을 때 화면
입력받은 id, password, name, gender, email가 표시됨



