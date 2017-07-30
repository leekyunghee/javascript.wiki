객체 지향 이야기가 나오면 상속을 많이 떠올린다. 

inheritance가 아닌 extends 로 개념을 바꾼다. 

* 프로토타입 

- 자바스크립트 OOP를 구현하는 기반 오브젝트 (밑바탕) 

프로토타입은 기반 역할을 할 뿐 

- prototype 오브젝트에 메서드 연결 

- 오브젝트이므로 {이름: 코드} 형태로 작성

String 빌트인 오브젝트에는 다수의 메서드가 있음 

String.prototype.concat

String.prototype.indexOf

prototype에 메서드가 연결되 있음 

**** 프로토 타입으로 OOP를 구현하는 것은 아님. 상속을 받아 구현을 할 수 있음. ****

var Home = function() {};

**** function 오브젝트에 prototype이 있음 **** 

prototype에 연결된 함수 중에 concat과 indexof가 있는지 확인 

Home.prototype.getCount = function() {

return 123;

}

// Home.prototype에 getCount가 연결된 것을 확인한다. 

**** 함수는 객체다라는 개념

**** 함수 자체로 new 연산자로 인스턴스를 만들 수 있으므로 객체로 개념을 갖기 

자바스크립트 객체 형태 

* Object {} 오브젝트 형태

* Function 오브젝트 형태 

Man = function() {....}

Man.prototype.eat = function(param){코드}

Man.prototype.qty = 3; 사용 안함.




* 프로퍼티

property, attribute(속성) 

key : value 형태가 프로퍼티다.

Value = function() {....}
Value.prototype.add = function(param){코드}

객체는 프로퍼티 모음

오브젝트(객체) 이름: Value, Value.prototype

프로퍼티: {add: function(param){ 코드 }}      // add는 문자열. 변수 이름을 쓸 수 없음. 다른 변수를 참조하는게 아님. 자체가 문자열. 다른 밖에 

있는 것을 참조 할 수 없음. ES6는 가능 symbol : key: value 를 사용함 

프로퍼티 이름: add 

프로퍼티 값: function(param) { 코드 }



ES6부터는 key : value와 name : value의 범위가 달라짐 

* JSON.parse() = > json포맷에 맞게 ""를 제거 해주는 역할 

값이 function() {...}이고, 값 타입이 function 

"qty: 3" 에서 값이 3이고, 값 타입이 number



ex) key: value 와 name: value의 차이 

//Symbols

https://www.slideshare.net/WooyoungCho/ecmascript-6-64456124

https://www.slideshare.net/WooyoungCho/ecmascript-6-64456124

ex) 함수 메소드의 차이

앞뒤 관계를 맞게 쓰고 있는 것인지 



인스턴스 

- 오브젝트로 생성한 오브젝트 

- 하나 이상 다수를 생성할 수 있음 

---- Value = function() { };

Value.prototype = { }

new Value()

값을 다르게 가져가기 위해서 인스턴스를 만든다. 

* 싱글톤 오브젝트 : new 연산자를 사용할 수 없음. 인스턴스 생성 불가 

---- Value = {add: function(param){ 코드 }} 

Value 가 namespace 역할 


함수 인식

* 요구사항 

  - 함수를 사용하여 지정한 값(데이터)을 연결하고 결과를 출력하세요.

* 함수가 포함된 오브젝트 선택

  - 오브젝트.함수 형태로 호출해야 하기 때문. Object.속한 메소드를 호출해야 한다. 

* 데이터 타입에 따라 오브젝트가 결정된다. 


오브젝트.함수(파라미터) 호출 
 
오브젝트를 생성해야 함수를 호출 할 수 있음.

함수가 호출되어 실행되면 파라미터로 넘겨준 데이터를 연결하고 반환한다. 

// ECMA6

http://maczniak.github.io/bootstrap/scaffolding.html

http://maczniak.github.io/bootstrap/scaffolding.html

