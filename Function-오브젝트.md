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


자바스크립트 오버로딩 개념을 가지고 있지 않다



함수 안에서 함수를 호출 하는 재귀함수

변수 할당과 함수 이름을 작성한 형태 

inside 이름으로 Function 인스턴스를 생성하고 ouside에 할당한다

함수 밖에서 inside 함수 호출 불가 에러 발생
- outside()를 호출하여 안으로 이동한 후 inside() 호풀 가능

함수 안에서 inside() 함수를 호출하는 것은 자신을 호출하는 것.
- 무한으로 호출하게 되므로 함수가 종료되도록 조치를 취해야 한다.

함수 안에서 자신을 호출하는 형태를 재귀함수라고 한다

변수 할당과 함수 이름을 같이 사용하는 것은 좋은 형태가 아니다.

window.onload = function() {

var outside = function inside(param) {
    if (param === 102) {
        return param;
    } 
console.log(param);
return inside(param - 1);
};
console.log(outside(100));
var dummy;
}


***** toString()

object객체도 있고, array객체도 있고, function오브젝트도 있음 
key: value로를 문자열로 바꿈, 배열을 문자열로 바꿈, Function 오브젝트를 문자열로 바꿈 : 왜 바꿀까? 

함수 코드를 문자열로 반환

모든 빌트인 오브젝트에서 Object 오브젝트를 상속 받으므로 모든 오브젝트에 toString이 존재하지만 오브젝트마다 반환 형태 다름 

function 오브젝트에 toString이 있어야 하는 이유 

******* call()

getTotal.call(this, 10,20);

getTotal() 함수를 호출하면서 10과 20을 파라미터로 넘겨 줌 

* 첫번째 파라미터 

호출된 함수에서 this로 참조할 오브젝트 지정

첫번째 파라미터에 this를 지정하기 위해 call을 씀 

일반적으로 this를 사용하지만, 다른 오브젝트 지정 가능 

호출된 함수의 파라미터로 넘어가지 않고

두번째 파라미터가 첫번째 파라미터로 넘어감 

논리 전개는 this와 함께 중고급 과정에서 다룸

* apply()

call과 apply의 차이 

call은 파라메터로 넘어가는게 정해져 있음

가변적일 때 apply를 쓴다.

파라미터 수가 유동적일 때 사용 

- 호출받는 파라미터 이름 매핑이 어려워 가독성 떨어짐 

arguments는 배열 형태의 오브젝트 

정확하게는 Array-like 오브젝트 (ES6 스펙에 있는 용어) : ES6에서 다룸 

호출 받는 함수에 파라미터 작성과 관계없이 호출한 함수에서 넘겨준 파라미터 값이 순서대로 설정된다.



******* 자바스크립트는 key : value 형태로 저장된다.

apply , arguments 사용 

오브젝트 객체다 

length 프로퍼티를 가진다. 전체의 key , value 개수를 가진다. 

var total = 0;

for(var k=0; k < arguments.length; k++) 가능
 
  { total += arguments[k] ;}
  
  return total;
}

: 배열이 돌아가는 것 같지만 array-like 이 됨



Boolean 오브젝트

Number, String 빌트인 오브젝트 (메소드, 함수를 가짐)

값 또는 비교문에서 사용 

값이 undefined 또는 null이면 false로 인식

숫자 타입으로 0 또는 NaN이면 false로 인식, 값이 있으면 true로 인식

문자열 타입에서 값이 빈 문자열이면 false로 인식, 값이 있으면 true로 인식

값 변환 기준 

오브젝트이면 true로 인식

Object로 생성하면 Boolean 오브젝트가 되고

파라미터 값을 프리미티브에 설정 


***** new Boolean

새로운 boolean 오브젝트를 생성하여 반환

파라미터 값을 true/false

***** Math

프로포터 리스트 

Math 상수

E

LN10

LN2

딥러닝 : 그때 그때 가서 공부 해야 함. 개발자의 삶

math 함수 

abs() console.log(Math.abs(-123));

음수 무한대 console.log(Math.abs - infinity);

floor() 소수 이하 버림. 정숫값 반환, 남은 값이 음수이면 -1을 더해 반환 

ceil() 소수 이하 값을 버리고 정숫값 반환, 남은 값이 양수이면 1을 더해 반환, 0보다 작고 -1보다 크면 1을 반환 

round() 값이 양수이면 소수 이하 첫째 자리에서 반올림 하여 반환, 값이 음수이면 소수 이하 첫째 자리에서 반내림하여 반환

0보다 크면서 0.5보다 작으면 +0을 반환

0보다 작으면서 -0.5이상이면 -0을 반환

max()

min()

random 0에서 1미만 난수

log()
 
cos()


컴퓨터는 값을 저장하면 메모리에 0, 1을 저장 









random()

요구사항 

1. 난수를 10개 발생 시킵니다.

2. 가장 작은 값을 출력하세요.

3. 가장 큰 값을 출력하세요.      // absending

4. 평균 값을 출력하세요.        // descending

Math.random();


for(var i = 0; i <= 9; i++) {
   r = Math.random();
}

console.log(r.);



pow()

sqrt()


***** Date 오브젝트 

년월일, 시분초, 밀리초(millisecond) 제공

밀리초가 프리미티브 값이며, 시간값(Time Value) 이라고 부름


UTC 기준 




******* Object 오브젝트 

추가된 것은 모두 함수이며 메소드 없음

new 연산자로 생성한 인스턴스에 함수가 할당되지 않으므로 

함수에 값을 파라미터로 넘겨주어 처리

******* 인스턴스 생성 목적

프로퍼티 이름은 같지만 인스턴스마다 다른 값을 가지려는 것

Object의 prototype에 연결된 메소드는 모든 빌트인 오브젝트에 상속

그런데 상속할 필요가 없다면 함수가 효율적

* Object 객체(오브젝트)에 추가된 함수는 이런 사상 


* Object 함수 

프로퍼티 디스크립터

value 설정할 값 

writable 값 변경 여부

get 값 변환 프로퍼티 함수

set 값 설정 프로퍼티 함수 

enumerable 프로퍼티 열거 가능 여부

configurable

defineProperty()

Object에 프로퍼티를 추가하거나 프로퍼티 속성 변경

ES3의 프로퍼티 처리 방법 

var obj = {};

obj.add = "더하기";

obj["add"] = "더하기";

제약없이 Object에 프로퍼티 추가, 프로퍼티 값 변경 가능 

ES5에서는 제약을 줄 수 있다.

프로퍼티 : key : value 

프로퍼티 마다 상태값을 가지고 있음 

변경, 삭제, 열거 각각에 대한 허용 상태일 때만 가능

프로퍼티를 추가할 때 상태 설정


디스크립터

프로퍼티와 속성의 차이 

key : value 

자바스크립트에서의 프로퍼티와 어트리뷰트는 다르다.

속성은 프로퍼티를 수식하는 역할



* 속성

writable 속성

enumerable 속성

get 속성

getter 

아래 코드에서 defineProperty 함수를 실행하면 book 프로퍼티에 get 연결. 타입은 함수

book = {get: function() {...} 형태가 됨

result = obj.book; 코드를 만나면 obj.book에 연결된 get 함수가 호출되고 함수에서 반환한 "책"을 result 변수에 할당

obj.book.get() 형태로 호출하면 에러 발생 

var obj = {};

Object.defineProperty(obj, 'book', { 

get: function() {return '책';}

});

result = obj.book;

console.log(result);



***** get 속성 

var obj = {};

Object.defineProperty(obj, 'book', {

   get: function() {
 
      return '책';
   }

});

result = obj.book;

console.log(result);


* getOwnPropertyDescriptor()

프로퍼티 디스크립터에 속한 속성 반환


* defineProperties()

다수의 프로퍼티를 추가하거나 


* getOwnPropertyNames()

오브젝트의 프로퍼티 이름을 배열로 변환

상속 받은것을 제외하고 자신이 만든 것만 대상

열거 가능 여부를 체크하지 않음 

* keys()

열거 가능한 프로퍼티 이름을 반환




* getPrototypeOf()



* 프로토타입에 연결된 형태를 가진다. 객체 지향 개념

Book.prototype = {

   getValue = function() {},

   getAmount = function() {}

}
var obj = new Book();

참조한다 = 쉐어링 sharing 

preventExtensions()

오브젝트에 프로퍼티 추가 금지 설정 

프로퍼티 삭제, 변경은 가능 

추가 금지를 설정하면 추가 가능으로 변경 불가 

// 오브젝트에 프로퍼티 추가 금지 설정

Book.prototype.getValue = function() {};

// 추가 금지 설정 

var obj = new Book();

Object.preventExtensions(obj);

// 에러가 발생하지 않지만 추가 할 수 없음 

obj.getAmount = function(){};


* isExtensible() 

// 오브젝트에 프로퍼티 추가 금지 여부

// true 추가 기능, false 

* seal() 

오브젝트에 프로퍼티 추가, 삭제 금지 설정 


* isSeald()

* isFrozen()
