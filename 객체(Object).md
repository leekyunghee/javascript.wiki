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





************* 메커니즘 **************

빌트인 타입, 빌트인 오브젝트 

렌더링하면서 빌트인 타입과 오브젝트 생성

따라서 필요한 처리를 하지 않아도 오브젝트를 사용할 수 있음

즉 new 연산자로 인스턴스를 생성하지 않아도 되므로 (엔진이 만들어주므로) 데이터 타입에 따른 오브젝트 인식과 함수 호출 가능 

오브젝트를 알아서 만들어 주므로 우리는 사용하기만 하면됨


function book.prototype.constructor       // Value = function() { };         a = new book(); a.add, a.divide로 가져다 쓸수 있으

므로 인스턴스를 만든다. book.prototype을 일일히 쓸 수 없으므로 


new book();

new 연산자가 constructor를 호출 하는 것 임. 

book 자체가 오브젝트 이므로 

* new 연산자 

new가 인스턴스를 만드는것이 아니라 컨트롤러 역할 . new 인스턴스를 만들기 위해 쓴다.

인스턴스 생성, 반환
- constructor 위치에 지정한 생성자를 호출하여 
새로운 오브젝트를 생성하여 반환

생성자 형태
var Sports = function() {};
Sports.prototype.getItem = function() {

return "basketball";

}

//생성한 오브젝트에 getItem 메소드 존재를 확인한다.

var sportsObj = new Sports();


var obj = new String("baseball");

==============================================================================

window.onload = function() {
var obj = new String("baseball”);     // obj = String 
debugger;

var Sports = function() {}  // Sports = function() 
Sports.prototype.getItem = function() { return "basketball"; }

var sportsObj = new Sports();
var dummy;
}

Scope
obj : String
__proto__     : prototype에 연결되어 있는것을 전부 가짐. 참조. sharing (공유) 하기 위해 
글자 하나씩 쪼개서 저장한다. 

window.onload를 쓰지 않으면 global에 잡힌다.
Scope > Local에 들어가게 한다. 

프로토타입과 new연산자로 만든 인스턴스를 연결 해준다. 



* instanceof 연산자   MDN Instanceof 연산자 찾아보기 


인스턴스  =  오브젝트 

var obj = new String("baseball")

new 연산자로 생성한 인스턴스 인지 물어본다. 


* Object 분류 

Object 형태 분류

- 오브젝트 {}

- 빌트인 오브젝트 : 렌더링 할 때 

- 네이티브 오브젝트 : 실행할 때 만들어지는 오브젝트 : 자바스크립트 프로그램을 실행할 때 생성하는 오브젝트 

- 호스트 오브젝트 : 자바스크립트 실행 환경을 지원하기 위한 오브젝트 DOM 오브젝트 ex) getElementsById DOM 메서드 



******************** 프로퍼티 리스트 *********************

Object 

new Object() 인스턴스 생성 

Object() new Object()와 같음 



Object.prototype 

constructor 생성자 

toString() 문자열 표시 반환

toLocaleString() 지역화 문자열로 반환 

valueOf 프리미티브 값 반환 

hasOwnProperty() 프로퍼티 소유 여부 반환

isPropertyOf() prototype에 오브젝트 존재 여부 반환

propertyIsEnumerable()

=======================================================

인스턴스를 찍으면 인스턴스의 메소드를 찍는것이 아님 primitive 개념 

var obj = new String("123")

console.log(obj) // 123

========================================================

상속을 받을 때는 prototype의 것을 가져옴

모든 오브젝트에 다 들어가 있음. 프로토타입에 있는 것을 상속 


* new Object()

인스턴스 생성 반환 

파라미터에지정한 데이터 타입에 따라 오브젝트 타입 결정  : 오브젝트를 만드는데 넘버 오브젝트를 만듦 ex) Number 

파라미터 값이 언디파인드, 널이면 빈 Object 인스턴스 반환 

// 파라미터를 지정하지 않으면 Object 오브젝트를 생성하여 반환 

var obj = new Object();  console.log(obj) // [object Object]


primitive 값을 지원하기 때문에 

primitive 값을 지원하는 빌트인 오브젝트는 인스턴스를 출력하면 인스턴스를 출력하지 않고 인스턴스를 생성할 때 파라미터에 지정한 값을 출력한다. 

obj = new Object(12345);

console.log(obj) // 12345



* 오브젝트 {}

var obj = {}

var obj = new Object() 와 같음 

{} 표기를 Object Literal이라고 부름 

Hash, 연산 배열이라고 부르지만 

자바스크립트 정식 명칭은 오브젝트임 


* Object 구성

Object 

Object 객체(Object) 

Object.prototype

- prototype 오브젝트 

함수

Object.prototype.constructor

Object 생성자 

메소드


* 함수와 메소드 ***** 중요한 개념 ***** 

함수: 오브젝트에 연결 

예: Object.create() (함수)

메소드 : 오브젝트.prototype에 연결 

Object.prototype.toString()


호출 방법

함수: Object.create()

메소드: Object.prototype.toString() // 6개만 들어옴

또는 인스턴스를 생성하여 인스턴스.toString()

******** 오브젝트로 다이렉트로 쓸 것인지, 프로토타입으로 연결해서 쓸 것인지, 인스턴스로 갈것인지 함수 레벨로 갈 것인지 정해야 함 *********


var obj = Object;

console.log(Object.create)

prototype에 연결된 메소드를 출력한다. 

console.log(Object.prototype.toString)

Object 인스턴스를 생성하고 인스턴스의 valueOf메소드를 출력한다.

var newObj = new Object();

console.log(newObj.valueOf);

newObj 구조를 살펴본다. // prototype에 연결된 메소드만 표시되는 것을 확인한다. 


* 함수 형태를 많이 쓴다.

* 메소드는 함수와 다르다.

각각의 인스턴스를 만들어서 각각의 객체가 관리하는 목적을 가짐 

프로퍼티에 연결되는 메소드는 인스턴스 단위로 쓰기 위함 


Object.prototype 

var obj = new Number(123);

* 모든 인스턴스에 Object 인스턴스 상속 
 
Object.prototype에 연결된 메소드로 인스턴스를 생성하여 obj에 상속

* Object의 메소드 호출 방법

Object.prototype.toStirng() 메소드를 

Object를 지정하지 않고 obj.toString() 형태로 호출 


***** nodeJS는 상속을 할 때나 등등 주의해서 사용해야 함

***** 모듈, 컴포넌트 단위로 가는 angular, react 등

 
ES6에서 상속에 관해 쉽게 만들어져 있음.

다이어그램으로 그려나가면서 적어야 함.


toString() 

함수의 파라미터에 변환할 값을 지정하지 않고 

object 위치에 오브젝트가 아닌 인스턴스 지정

파라미터 사용 불가


* toString() 매커니즘 

대부분의 빌트인 오브젝트에 toString()이 존재하며 

모든 인스턴스에 Object.prototype.toString()이 인스턴스로 상속 됨

빌트인 오브젝트가 toString()을 갖고 있으며 

빌트인 오브젝트의 toString이 호출되고 

갖고 있지 않으면 상속 받은 Object 인스턴스의 toString()이 호출 됨

ex) null null을 toString으로 찍으면 Object 반환 

 

Object.toString() 하면 에러가 나야함 . toString은 prototype에 있으므로

toString() 앞에 작성한 Object가 인스턴스가 아니므로

Object.toString()이 호출되며 Object 생성자 함수 코드가 출력된다. (constructor가 오브젝트 전체를 참조하고 있으므로)

console.log(Object.toString());

var obj = new Object();    // function Object() { [native code] }
console.log(obj.toString());   // [object Object]


Number 인스턴스를 생성하여 toString() 호출 

Object 인스턴스가 아닌 Number 인스턴스의 toString()이 호출되며 Number 인스턴스의 프리미티브 값을 문자열로 변환하여 반환

toString()에 파라미터가 없으므로 

obj.toString()으로 호출하면 newObj를 지정할 수 없다.

var newObj = new Number(12);

console.log(newObj.toString());   // 12 



// Array도 Number와 마찬가지
newObj = new Array(12,34);

console.log(newObj.toString());   // 12, 34 

//상속과 추상화의 개념

//오버라이드 개념 중요 





Array오브젝트의 toString() 메소드가 호출된다.

var value = [1,2,3];

console.log([1,2,3].toString();

console.log(typeof value.toString());




// 테스트 

var value = [1,2,3]; 

console.log([1,2,3].toString()); 

console.log(typeof value.toString()); debugger;