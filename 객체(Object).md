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

window.onload = function() {

var value = [1,2,3]; 

console.log([1,2,3].toString()); 

console.log(typeof value.toString()); debugger;

}



* valueOf

오브젝트의 프리미티브 값 반환

boolean, date, number, string 오브젝트

new 할 때 인스턴스를 반환하면 파라미터에 넣어준 값을 반환 해줌 

4개 오브젝트는 자신의 valueOf가 호출되고 다른 오브젝트는 Object.prototype.valueOf가 호출된다. 

프리미티브 값이 없으므로 인스턴스 타입을 문자열로 반환 

4개가 아닌 경우 인스턴스 타입을 문자열로 반환 



primitive 값을 제공하는 boolean, date, number, string 오브젝트의 프리미티브 값을 valueOf()로 출력하세요.

Number.prototype.valueOf()가 호출되며 프리미티브 값을 반환한다.

console.log(new Number(123).valueOf());

call 

Object의 valueOf로 배열 값을 구하면 배열 오브젝트가 반환 된다. 

- Object.prototype.valueOf.call([1,2,3])



* hasOwnProperty()

인스턴스 소유의 프로퍼티 존재 여부 반환

인스턴스에 파라미터 이름이 존재하면 true반환

존재하지 않으면 false 반환

프로퍼티 값을 체크하지 않고 존재 여부만 체크 

프로퍼티가 __proto__에 존재하더라도 자신이 만든 것이 아니라 상속받은 프로퍼티이므로 false 반환




작성 방법

object 위치에 오브젝트가 아닌 인스턴스 지정 

파라미터를 내부에서 문자열로 변환하므로 숫자 지정 가능 


// 인스턴스에 프로퍼티 이름(value)과 값(123을) 설정한다. 

var obj = new Object();

obj.value = 123;   

// 인스턴스에 직접 프로퍼티를 설정했으므로 

// 자신 소유가 되어 true가 반환된다. 

console.log(obj.hasOwnProperty('value');

// 값은 체크하지 않고 프로퍼티의 존재 여부만 체크한다.

obj.undef = undefined;

console.log(obj.hasOwnProperty('undef');


// obj는 Object.prototype에 연결된 메소드로 생성한 인스턴스 

// 따라서 hasOwnProperty 는 자신이 소유한 것이 아니라 

// Object.prototype 소유이므로 false 반환 // 상속받은 개념   own 개념이 아님. 내것이 아님 

console.log(obj.hasOwnProperty('hasOwnProperty'));




* prototype chain 


prototype 오브젝트에 오브젝트를 연결하고 연결된 오브젝트의 prototype에 다시 오브젝트를 연결 

따라서 세 개의 오브젝트가 연결된 형태가 되며 이 형태를 prototype chain 이라고 함 

* 연결 

아래는 함수를 prototype에 연결한 형태 

function Sports(){}

Sports.prototype {soccer: function() {}}


* 상속

아래는 오브젝트를 인스턴스로 생성하여 상속 받은 형태

function soccer() {} 

Sports.prototype = new soccer();

var obj = new Sports();


연결과 상속의 차이 

연결 : 오브젝트 연결

상속 : 인스턴스 연결 



* propertyIsEnumerable


ES5에서 추가된 내용 enumerable: false 

var music = Object.defineProperty({},'title', {
   enumerable: false 
});

console.log(music.propertyIsEnumerable('title'));

for in 문으로 사용할 수 있는 읽을 수 있는 Object 를 말함. 열거라고 함 


어떤 프로퍼티에 삭제, 연결 할 수 없음 프로퍼티 단위로 제약을 줄 수 있음 

propertyIsEnumerable()




http://jusungpark.tistory.com/38










*********************** 코딩 실습 *************************

오브젝트 타입을 문자열로 반환하는 공통 함수를 만드세요 

- 오브젝트 대상 : Object, Number, Array, String

String Object

toString 

* 힌트 

1. 각 오브젝트의 인스턴스 생성.  //var obj = new String("test"); 

new Object(), new Number()형태

2. Object 오브젝트의 toString()으로 인스턴스를 문자열로 반환  //obj.toString();

[object Number] 형태가 된다. 

3. 문자열로 변환한 변수 이름을 convert라고 할 때 

convert.replace("[object", "").replace("]", ""); 메소드를 실행하면 "Number"만 남게되며 이 값을 출력 


Global 오브젝트

개요 

* 글로벌 오브젝트(Global Object) 

전역 객체 라는 단어보다 Global 오브젝트로 사용 

built-in 오브젝트 

자바스크립트가 생성, 개발자 생성 불가

number, array등은 new 연산자로 인스턴스를 만들 수 있지만 

* 전체를 통해 하나만 존재 

전체 기준 모든 <script>

**** 오브젝트를 지정하지 않고 함수, 프로퍼티 사용 ***** 중요

인스턴스를 생성할 수 없음 . new 연산자 사용 불가 

따라서 메소드가 아닌 함수

prototype 존재 여부는 엔진 게발자에게 일임   ====>  프로토타입이 있을 필요가 없음 prototype에 연결된 인스턴스를 만들기 때문에 

* 함수, 프로퍼티 

- 글로벌 오브젝트의 함수를 글로벌 함수

- 프로퍼티를 글로벌 프로퍼티로 부름


프로토타입이 있을 필요가 없음 prototype에 연결된 인스턴스를 만들기 때문에 

오브젝트를 지정하지 않아도 함수나 메소드를 사용

프로퍼티 리스트 

값 프로퍼티 

NaN

Infinity

undefined 

함수 프로퍼티 

isNan

isFinite

parseInt

parseFloat

eval 문자열 값을 자바스크립트 코드로 간주하여 실행 

encodeURI

encodeURIComponent

decodeURI

decodeURIComponent


생성자 프로퍼티 

Array, Boolean, Date, Error, EvalError, Function, Number, Object, RangeError, ReferenceError, String, SyntaxError, 

TypeError, URIError 

이외 프로퍼티 

Math

JSON
프로토타입이 없기 떄문에 인스턴스를 만들 수 없음 



* 글로벌 프로퍼티

종류 

NaN

Infinity

undefined 

외부에서 프로퍼티 값 변경 불가 

delete 연산자로 삭제 불가 

for in 문으로 열거 불가

오브젝트를 지정하지 않고 프로퍼티 접근

window 오브젝트가 글로벌 오브젝트는 아니지만 글로벌 오브젝트를 참조하도록 브라우저가 제공하므로 

window.NaN으로 사용 가능


프로퍼티이므로 오브젝트에 속해야 한다.

프로퍼티도 오브젝트 이므로 

undefined 앞에 오브젝트를 작성하지 않은 것은 

글로벌 오브젝트의 프로퍼티 이기 때문이며 

글로벌 오브젝트의 함수와 프로퍼티는 오브젝트를 지정하지 않는다. 

var value;

console.log(undefined);   // 글로벌 오브젝트 이므로 undefined 반환


// window를 지정해도 글로벌 오브젝트로 인식한다. 
console.log(window.NaN);



* isNaN()

파라미터 String

반환 Boolean 

// 숫자이므로 false
console.log(isNaN(11));  // false 

console.log(isNaN('34')); // 문자열 타입이지만 숫자로 변환할 수 있으므로 false

console.log(isNaN('AB')); // 문자열 이므로 true 



* parseInt() 

파라미터 값을 진수를 적용한 정숫값으로 변환하여 반환

파라미터 값이 123.45이면 123을 반환

값이 123ABC이면 123을 반환 

object는 글로벌 오브젝트 이므로 지정하지 않음

첫번째 파라미터에 변환할 값 지정 

두번째 파라미터에 적용할 진수. 디폴트: 10진수

값이 13이고 16진수일 때 19로 변환하여 반환

파라미터 Number : 값, 문자열로 작성가능
 
파라미터 Number : 진수, 디폴트: 10진수

반환 : boolean 

parseFloat 

eval() 절대로 쓰지말 것 

파라미터의 문자열 값을 자바스크립트 코드로 간주하여 실행 

실행 결과에서 값을 반환하지 않으면 undefined 반환

파라미터가 문자열이 아니면 작성한 것을 그대로 반환 

object는 글로벌 오브젝트 이므로 지정하지 않음 

파라미터에 자바스크립트 코드를 문자열로 작성

eval("console.log(parseInt('-12345'))");

eval("use strict; console.log(parseInt('-12345'))"); // 에러발생 



* encodeURI()


* decodeURI()


프로퍼티 리스트 

String

String.prototype 

valueOf() 프리미티브 값 반환 

match() 문자열로 패턴을 매치시킨다. 

new String() 

var result = new String(123); 형태 보다는 아래 형태를 더 사용한다. 


var result = "123" 

"123".split();



* String()


* length 프로퍼티 

var value = "ABC";

console.log(value.length);

value = 12345;

console.log(value.length)   // undefined


value 변수가 Number타입이므로 Number 빌트인 오브젝트의 length 프로퍼티를 사용하여 value 변수 값의 length를 구한다. 

그런데 Number 오브젝트에는 length 프로퍼티가 없다. 

그래서  undefined가 반환 된다.



// String 오브젝트에는 length 프로퍼티가 있으며 
// 문자열의 문자수를 반환 하므로 5가 출력된다. 

console.log(value.toString().length);




2017 0806 


********* Number 오브젝트 *********** 

클래스를 만들면 생성자가 있고 
공통 사용 함수들 
프로토타입에 연결되는 메소드들 

**** 프로퍼티 리스트 ****

Number

new Number() 인스턴스 생성

- 새로운 Number 오브젝트를 생성하여 반환 

- 파라미터 값이 프리미티브 값이 됨. 값을 지정하지 않으면 0이됨 

* 오브젝트와 인스턴스를 구분 

- 인스턴스에는 넘버 함수가 없다. new 연산자로 만든것은 인스턴스. 아닌 것은 오브젝트 

* 함수와 메소드 구분

메소드는 프로토타입에 연결되어 있음 

Number() 숫자 값으로 변환하여 반환

Number.prototype

constructor

toString()

valueOf()

toFixed()


############# Number

// 인스턴스를 생성하고 파라미터 값을 프리미티브 값으로 설정 

var obj = new Number(123);

// 인스턴스를 출력하면 프리미티브 값 반환    // 엔진 내부에 값을 저장하는 영역이 있음 = 프리미티브 변수 = 프로퍼티 

프리미티브를 가진 것이라면 인스턴스를 출력하는것이 아니고 값을 출력함. 

console.log(obj);

// 파라미터 값을 지정하지 않으면 0 설정 

console.log(new Number());

// 숫자 값으로 변환하여 설정

console.log(new Number(true));     // 1로 바뀜   // 타입에 맞지 않는 값을 넣으면 error 자바스크립트는 에러를 피하려는 경향이 있으므로 

// NaN

console.log(new Number('ABC'));


################## Number()

숫자값으로 변환하여 반환

문자열 타입이라도 값이 숫자이면 반환

인스턴스를 만들지 않고 값만 반환함. 

파라미터 값을지정하지 않으면 0 반환

//Number 오브젝트가 아닌 값

var one = Number(123);         // 메소드가 없음 인스턴스가 아니므로 

console.log(typeof one);

// 값이 아닌 object 
var two = new Number(123);

console.log(typeof two);

// 소수값 반환

console.log(Number('123.456'));

// 문자열 타입이지만 값이 숫자이므로 변환하여 반환

console.log(Number('456'));

// 문자열 타입이면 NaN

console.log(Number('ABC'));

// 16진수는 10진수로 변환하여 반환
console.log(Number(0x14));

// true: 1 false:0으로 반환 

// null은 0으로 변환 

// undefined는 NaN으로 변환


******* null과 undefined 차이 *******

// null도 undefined도 둘다 값이 없는데 왜 다른가  // null 프로세스를 한것 undefined는 하지 않은 것이라는 측면으로 접근 하므로 다르므로 null은 0

var hot; =====> undefiend  // 변수를 선언만 한 것

var hot = null ======> // 값을 준 것 


// 인스턴스를 지정하면 프리미티브 값 반환 // console.log(Number(new Number123)));  // 이렇게 코드를 짤 이유는 없음. 




null, undefined, false와 같이 취급 됨. 모두 0임



******* parseInt(), parseFloat()와 Number의 차이 ******* 

String 타입의 숫자를 Number 타입으로 변환

parseInt() 

- 글로벌 오브젝트에 존재 // 글로벌 오브젝트에는 공통분모 역할, 추상화 레벨에 해당하는 것들만 있어야 함 es6에서는 Number.parseInt 로 변경됨 

Number 처리는 모든 오브젝트의 공통 처리가 아님

- 정수 값 반환, 소수 이하 짤림(장점이자 단점), Number()는 유지 

- "123ABC"를 123으로 변환, Number()는 NaN

parseInt():  문자열을 제외 시키려는 의도를 가지고 있음.

진수 지정 가능, Number()는 진수 불가 





******** Number 상수


Number.MAX_VALUE

Number.MIN_VALUE

Number.NaN

Number.POSITIVE_INFINITY

Number.NEGATIVE_INFINITY

상수는 변경, 삭제할 수 없음

인스턴스에 할당되지 않은 오브젝트 프로퍼티


***** toString

from number to string

문자열로 변환하여 반환

***** 두번째 파라미터를 지정하지 않으면 10진수 적용 *****

***** Object 객체(오브젝트)의 toString은 Object를 문자열로 변환 ***** 프로포타입에 연결된 6개의 메소드가 모든 객체에 상속되어 있음 엔진 측면

오브젝트 객체 == 함수로 나옴. (추가 설명) 프로토타입에 연결된 것이 아니라 함수로 나옴. 함수는 상속이 안되므로

Number 오브젝트의 toString()은 숫자를 문자열로 변환

var value = 17;

// value 변수의 값을 문자열 타입으로 평가하여 비교하므로 false 반환

console.log(17 === value.toString());

17을 16진수로 변환 

value.toString(16);

스펙은 알고리즘까지 제공하지 않을수도 있다. 

****** valueOf()

생성한 인스턴스에 값을 지정해주면 프리미티브 값을 지정해줌.

Number 인스턴스의 프리미티브 값 반환

오브젝트.prototype.valueOf에 실행되지 않도록 지정한 값을 실행 하도록 

// 문자열 123을 숫자로 변환하여 인스턴스 생성

var obj = new Number("123");

// 인스턴스의 프리미티브 값이 출력됨


// 변수를 지정한 형태

var value = 456;    // value == 값 

console.log(value.valueOf());


toExponential()

개요

숫자 값을 지수 표기로 변환하여 문자열로 반환

지수 표기 : decimal exponential notation

파라미터에 0 에서 20까지 소수 이하 자릿수 지정

NaN이면 NaN반환

표시 방법 

변환 대상의 첫번 째 자리를 정수로 표시하고 나머지는 소수로 표시

지수(e+)에 정수에서 소수로 변환 자릿수를 표시

// 변환 대상의 첫 번째 자리를 정수로 표시하고

// 나머지를 소수 이하에 표시

// 이어서 e+를 표시하고 소수로 변환된 자릿수를 표시

var value = 34;

console.log(value.toExponential(1));

toFixed()

개요

고정 소숫점 표기 

Math.round를 씀 

파라미터를 지정하지 않으면 소수 이하 첫 자리에서 반올림

소수 이하 자릿수가 파라미터 값보다 작으면 0을 첨부




ES3 ES5 내부의 아키텍처는 다르다 

Array 오브젝트 

배열 개요

배열 오브젝트 

2의 32승 -1개 작성 가능 

123, "ABC" 를 배열 엘리먼트라고 부름 

배열 전체를 엘리먼트 리스트 라고 함 

배열에 엘리먼트를 추가, 삭제 가능(불가능한 언어도 있음)

배열 특징 

작성한 순서가 순서 의미를 가짐

엘리먼트 위치를 인덱스라고 부름

왼쪽부터 0번 인덱스, 1번 인덱스

순서를 가지므로 처음부터 읽거나 인덱스를 지정하여 읽을 수 있음 

순서를 가진 값들을 저장하는 것이 목적. 그것이 아니면 배열 객체가 아닌 오브젝트 객체로 써야함 


배열 생성

대괄호로 생성(어레이 리터럴), new Array();로 생성과 같음 // 배열 인스턴스를 만드는 것이라고 생각할 것.

배열 초기값 생성   

var sports = [12,34];

자바스크립트가 지원하는 모든 오브젝트 작성 가능 

값을 자겅하지 않고 콤마만 작성하면 undefined가 설정 됨.

var value = [12, true, {book: "자바스크립트"} ]




*** length 프로퍼티

배열의 엘리먼트 수 반환

* length - 1 값이 마지막 인덱스 

* 배열을 생성할 때마다 배열 오브젝트에 length 프로퍼티 설정 

열거, 삭제는 할 수 없지만 값을 변경은 가능

length 프로퍼티 값을 변경하면 배열의 엘리먼트 수에 반영됨

var value = [1,2.3];

value.length = 5;

console.log(value);  [1, 2, 3, undefined, undefined]

3에서 2로 줄이면 줄인 엘리먼트 삭제

[1,2]


********* 엘리먼트 추가

배열에 엘리먼트 추가

삽입할 위치의 인덱스를 지정하여 추가



********** delete 연산자 

오브젝트에서 프로퍼티 삭제

삭제를 성공하면 true 반환, 실패하면 false 반환 

작성 방법 

object 위치에 삭제할 프로퍼티가 있는 오브젝트 지정

{key:value} 형태에서 프로퍼티 이름을 지정. delete sports.soccer;

배열의 엘리먼트를 삭제할 때는 인덱스를 지정. delete list[2];

// var 키워드로 변수를 선언하면 삭제 할 수 없다.

var value = 123;

console.log(delete value);

//var 키워드를 사용하지 않으면 글로벌 변수가 되며 

//delete 연산자로 삭제할 수 있다.

globalVal = 123;   // 논리적으로 보면 프로퍼티 이므로 삭제 가능 . 글로벌 오브젝트에 있는 프로퍼티 임. 변수가 아닌 프로퍼티 

console.log(delete globalVal);


**** delete 연산자 

삭제한 인덱스에 undefined가 설정된다. 

이는 배열 삭제에 있어 프로그램 언어의 일반적인 메커니즘 

삭제를 하면 배열의 엘리먼트 위치를 당겨야 하지만 당기지 않고 undefined를 설정한다. 

배열에 대한 기본적인 메커니즘때문에 이와같은 특징을 갖는다. 


///// 함수 프로퍼티 삭제 

funtion Sports(){}

메소드로 연결함 Sports.prototype.baseball = "야구"; 

var obj = new Sports();



// prototype 오브젝트로 생성한 인스턴스의 프로퍼티 삭제 불가

// true가 반환되므로 삭제된 것으로 인식 할 수 있다.

console.log(delete obj.baseball);

// 프로퍼티가 삭제되지 않고 프로퍼티 값이 출력된다. 



/////////delete 연산자

// 인스턴스는 삭제 불가 프로토타입에 연결된 프로퍼티 삭제 가능. 원본 이므로 

// prototype에 연결된 프로퍼티를 삭제하면 인스턴스의 프로퍼티도 삭제된다. 

////// 코딩 ////////

function abc() {  };

function Book() {}  // 단독으로 쓸 경우 소문자 // 단일 객체 

Book.prototype.yes24 = function() { };      // 대문자 // 원본

var js = new Book();  // js 크롬 브라우저 확인 // yes24 가 __proto__에 위치 

delete js.yes24 // 삭제 안됨 // js 인스턴스의 yes 24는 Book.prototype.yes24를 가져와서 만든 것 == 공유(sharing)  

// yes24 = function() {}; 

js.yes24();    // function 오브젝트만 만들어 놓는다. 호출 시점에 function 컴파일 한다. 





****** new Array()

새로운 Array 오브젝트를 생성하여 반환

파라미터를 작성한 수에 따라 배열 생성 기준이 다름

new Array()와 같이 파라미터를 지정하지 않으면 빈 배열 생성 


******** toString() 

배열의 엘리먼트를 문자열로 연결하여 반환

오버라이딩 : child에서 상속받은 메소드를 앞에서 가로챔 



****** concat()

배열에 파라미터 값을 첨부하여 반환

새로운 배열을 생성하여 반환하므로 배열 위치는 변하지 않음. 



****** push() 

맨뒤에 밀어 붙임

배열 끝에 파라미터 값을 첨부 

추가한 후의 배열 length 반환 


******* unshift()

배열 처음에 파라미터 값을 삽입

배열에 있던 엘리먼트는 뒤로 이동 

추가한 후의 length를 반환


join()  

배열의 엘리먼트와 분리자를 하나씩 결합하고 문자열로 연결하여 반환

[0]에 이어서 분리자 연결, 이어서 [1], 분리자 연결

마지막 엘리먼트 끝에 분리자를 첨부하지 않음 

join 대상 엘리먼트, 배열은 변경되지 않음 ex) sort 같은 것은 대상도 바뀌므로 save를 미리 해놔야 함. 

// 파라미터를 지정하지 않으면 콤마를 분리자로 사용

// 엘리먼트와 빈 문자열을 연결 사용. 빈도수 높음 



******* 코딩 실습 *********

<ul>
<li id="id1">id1</li>
</ul>

// <li> 엘리먼트를 10개 만들어 웹페이지에 표시한다.
// #id1에서 1은 일련번호로 1부터 10까지 사용한다.

1. for문 사용
2. 문자열을 배열에 추가
3. push(), join() 사용
4. document.body.innerHTML = join()으로 결합한 문자열 

var value = [];

for(var i=1; i < 10; i++) {

   var div = document.body.innerHTML.join("<ul><li id='id' + i>id '+i+' </li></ul>");

   value.push(div);

}



********* pop()

// 배열의 마지막 엘리먼트를 삭제하고 삭제한 엘리먼트를 반환

// 삭제한 엘리먼트 값이 undefined로 남지 않고 완전히 삭제됨

따라서 length 값이 하나 줄어듬

빈 배열이면 삭제할 수 없으며 undefined가 반환됨 


********* shift()

배열의 첫번째 엘리먼트를 삭제하고 삭제한 엘리먼트 반환

삭제한 엘리먼트 값이 undefined로 남지 않고 완전히 삭제 됨

따라서 length 값이 하나 줄어 듦

빈 값일 경우 삭제 불가 


********* sort()

배열의 엘리먼트 값을 승순으로 정렬하여 반환

정렬 기준

- 정렬 기준은 엘리먼트 값의 Unicode   // 유니코드 값 자체가 작아서 순서가 앞으로 옴.  

- Unicode 값이 작으면 앞에 오고 크면 뒤에 옴 

- sort 대상 배열도 정렬되어 순서가 바뀜 


역순 sort 제공하지 않음.

파라미터의 함수를 사용하여 역순 sort 가능

원본을 copy 해놔야 함. 엘리먼트 단위로 

var value = [4,3,2,1]

var result = value.sort();

sort 후 반환된 배열 // 1,2,3,4

sort 대상인 value 배열도 sort 된다. 


********** sort() 예제 

// 왼쪽에서 오른쪽으로 문자 하나씩 정렬

// 따라서 A01DL A1보다 앞에 온다.

console.log(['A1', 'A01', 'B2', 'B02'].sort());     // A01, A1, B02, B2



var value = [101, 26, 7, 1234]    // 유니코드로 정렬하기 때문에 결과를 보면 사람이 생각하는 것과 다름

value.sort();

// 자바스크립트가 숫자를 문자열로 변환하고 앞에서부터 하나씩 유니코드로 비교하여 sort 하기 떄문이다.

// 101과 26에서 1이 2보다 작으므로 다음 값은 비교하지 않기 때문

// 따라서 101이 26보다 작은 것으로 인식된다.


// 두번째 파라미터에 함수를 작성하여 사람이 인식하는 정렬 방법으로 바꿔야 한다. 





one(101) - two(26)의 결과는 양수이며 0 보다 큰 값을 반환하게 된다.

sort는 0보다 큰 값이 반환되면 배열에서 값의 위치를 바꾼다.

따라서 [26, 101, 7, 1234]

var value = [101, 26, 7, 1234];

value.sort(function(one, two) {

     return one - two;

});





********** 코딩 연습 ***********

var value = [101, 26, 7, 1234];

1. value 배열 값을 역순으로 sort하고 

2. sort 결과를 출력하세요. 





// sort를 사용하여 역순으로 출력한다. 

var value = [101, 26, 7, 1234];

value.sort();