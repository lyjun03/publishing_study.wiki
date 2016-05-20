````
<input type="속성" /> 기본 input 구조
속성 type 종류 = text, password, radio, checkbox, button, submit, reset, file
<fieldset></fieldset> = 입력창에 들어갈때는 fieldset을 감싸기
<legend></legend> = 


<input type="text" /><br /> 텍스트를 입력할 수 있는 박스
<input type="password" /><br /> 비멀번호를 입력할 수 있는 박스 **** 표시로뜸
<input type="radio" /> <br /> 단일 메뉴를 선택할 때 사용 예(동의힙나다, 동의하지 않습니다.)
<input type="checkbox" /><br /> 여러게의 메뉴를 선택할때 사용 (회원가입부분의 취미)
<input type="file" /><br /> 첨부파일을 올릴때 사용
<input type="button" value="확인"/><br /> 범용
<input type="submit" /> <br /> 데이터를 전송할 때 사용
<input type="reset" /> 양식(폼)내용을 초기화 할때 사용

<label for="userId">아이디:</label>
<input type="text" id="userId" />
input에서 id값을 주고 label 에서 for로 input에줫던 id값을 불러오면 두개가 한몸이 된다.

````