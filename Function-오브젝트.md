* new Function()

Function 인스턴스를 생성하여 반환

문자열로 파라미터에 함수/파라미터 작성

파라미터 수에 따라 인스턴스 생성 기준이 다름 

var obj = new Function("book", "return book;");

함수를 반환해준다. 

파라미터를 지정하지 않음

실행코드가 없는 Function 오브젝트 반환



* Function() 

new Function()과 Function()은 new를 쓰나 쓰지 않으나 오브젝트 = 인스턴스를 반환. 메소드가 함수를 가짐

function인스턴스를 생성하여 반환

처리 방법과 파라미터 작성은 new Function과 같음 


* 예외 : new Number()

오브젝트로 반환하는게 아니라 값을 바꿈 new Number()와 Number() 인스턴스를 반환하지 않고 값을 반환함. 값 안에 메소드나 함수가 없다는 뜻.



******* 함수 분류 *******

함수에 대한 정확한 개념을 가질 것

* 개요 

일반적으로 function 키워드를 사용하여 Function 오브젝트 생성  // 엔진이 키워드를 보고 자기가 알아서 오브젝트를 만든다. 오브젝트가 되어야 호출 가능 

하므로 (인스턴스)  

오브젝트가 아니면 그냥 텍스트에 불과함. 

function getBook(title){return title}; 

* function 오브젝트(인스턴스) 생성

자바스크립트 엔진이 function 키워드를 만나면 이름이 getBook인 오브젝트 생성 

new 연산자를 사용하지 않았으므로 오브젝트로 표기

성격 측면에서 보면 인스턴스

* function 오브젝트(3가지) 

- 빌트인 function 오브젝트  (엔진이 브라우저 안에 생성시켜 넣어준 오브젝트) : call, apply, bind 

- function 오브젝트

- function 인스턴스(new 사용), prototype 사용 


객체 지향 개념

객체는 오브젝트 

객체는 독립적이어야 함

인스턴스 

원본은 객체 

원래의 객체는 변하지 않고 값을 추가 하기위함 

인스턴스에는 this라는 개념이 동반됨.


**** 함수 생명 주기

함수 호출

function getBook(title) {return title};

var result = getBook("자바스크립트");


함수를 호출하면서 파라미터 값으로 "자바스크립트"를 넘겨 줌 

getBook() 앞에 오브젝트를 지정하지 않으면 글로벌 오브젝트의 함수    //ES5에 해당함 

* 함수 코드 실행

자바스크립트 엔진 컨트롤이 함수로 이동  // getBook이 function getBook()으로 이동 

파라미터 이름에 넘겨 받은 파라미터 값 매핑 

함수 블록 {} 안의 코드 실행

return 문에 관계없이 반환 값을 갖고 함수를 호출한 곳으로 돌아 감 

할당 연산자가 있으므로 반환된 값을 result 변수에 할당 


******* 함수 형태 *******

함수 선언문

function getBook(book){코드}

function 키워드, 함수 이름, 블록 {} 작성은 필수

파라미터, 블록 안의 코드 작성은 선택 

엔진이 function 키워드를 만나면 Function 오브젝트 생성

이때 함수 이름을 Function 오브젝트 이름으로 사용 





함수 표현식

var getBook = function(book){코드}





