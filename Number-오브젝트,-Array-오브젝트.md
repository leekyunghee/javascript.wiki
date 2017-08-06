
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

value.sort(function(one, two) {

     return -(one - two);

});


역순과 승순 




***** reverse() 

배열의 엘리먼트 위치를 역순으로 바꿈

엘리먼트의 값이 아닌 인덱스 기준으로 위치를 바꿈 => 값이 아닌 순서

대상 배열도 바뀜

****** slice()

첫번째 파라미터의 인덱스부터 두번째 파라미터의 인덱스 직전까지의 엘리먼트 반환

파라미터를 모두 작성하지 않으면 배열 전체를 반환

1. 첫번째 파라미터 

작성하지 않으면 0으로 간주

음수 값이면 length 프로퍼티 값을 더해 인덱스로 사용

그래도 음수이면 0을 사용

2. 두번째 파라미터 

작성하지 않으면 마지막 인덱스 사용

음수 값이면 length 프로퍼티 값을 더해 인덱스로 사용

변환한 시작 인덱스 값이 끝 값보다 크면 빈 배열 반환 

false 0으로 true 1로 

var value = [1,2,3,4,5,6,7];

value.slice(false, 3)   // 0부터 3직전까지 반환

***** splice

배열에서 엘리먼트를 삭제하고 새로운 엘리먼트를 삽입

삭제한 엘리먼트 반환

파라미터에 지정한 값에 따라 처리가 다름

첫번째 파라미터 

- 삭제 시작 인덱스 작성

- 음수 값을 작성하면 length 값을 더해 사용 

- 그래도 음수이면 0을 사용

- 파라미터 값이 length보다 크면 삭제하지 않음

- 파라미터를 작성하지 않으면 삭제하지 않고 빈 배열 변환 

두번째 파라미터 

삭제할 엘리먼트 수 작성

첫번째 파라미터의 인덱스부터 두번째 파라미터에 작성한 수만큼 삭제

새로운 배열을 생성하고 삭제된 엘리먼트를 설정하여 반환

값을 작성하지 않으면 length값 사용 

세번째 이후 파라미터

삭제한 인덱스에 삽입한 엘리먼트 작성

콤마로 구분해서 다수 작성 가능 



********** ES5 프로퍼티 리스트 

Array.isArray() 배열 여부 반환. 배열이면 true, 아니면 false반환

Array.prototype 

forEach

every()

some()

filter()

map()

reduce()

indexOf()

lastindexOf()

// callback 함수 작성할 것 



***** isArray()

- 체크 대상이 배열이면 true를, 아니면 false를 반환

- isArray는 함수이므로 Array.isArray() 형태로 호출

- 배열 인스턴스에 할당되지 않음

- 사용 빈도 높음 

인스턴스를 만들지 않아도 되므로 코딩하기 편하고 직관적.

자바스크립트는 타입이 없기 때문에 배열이 맞는지 물어봐야함

typeof연산자가 배열을 object로 반환하므로 배열 여부 인식 불가

console.log(typeof [1,2]);

반환 값이 true이며 배열을 나타낸다.

console.log(Array.isArray([1,2]));




//fallback 함수

//함수가 없을때 대신 호출되는 함수를 의미한다.

if(Array.isArray) {
   Array.isArray = function(args) {
   return Object.prototype.toString.call(args) === "[object Array]";
};

}

//오브젝트 타입을 인식 할 때 사용 

Object.prototype.toString.call(args) === "[object Array]";



****** forEach()

- 배열 엘리먼트를 하나씩 읽어가면서 콜백 함수 호출

- 반복 횟수는 forEach()를 시작할 때 결정됨

callback 함수 파라미터

- 엘리먼트 값, 인덱스, 전체 배열 순서 

- 지금 읽어들인 것, 그것의 인덱스, 전체 배열 순서는 보통 쓰지 않는다. 



실행 중에 배열 이 변경되었을 때

- 엘리먼트를 추가하면 처리하지 않음

- 현재 인덱스보다 큰 인덱스의 값을 변경하면 변경된 값을 사용

- 현재 인덱스보다 작은 인덱스의 값을 변경하면 처리하지 않음

- 현재 인덱스보다 큰 인덱스의 엘리먼트를 삭제하면 처리하지 않음

- break문과 continue문을 사용할 수 없음     // 끝까지 읽을 필요가 없을 때 // forEach는 끝까지 무조건 다 읽어야 함

- 콜백 함수에서 return; 문을 만나면 다음 엘리먼트를 처리

3번째 파라미터 

- callback함수에서 this로 참조할 오브젝트 지정 가능

객체지향에서는 this 없이는 안됨. 




[1,2,3].forEach(function(element, index, list) {     // 콜백 함수를 호출한다. - 배열 엘리먼트, 인덱스, 전체 배열 순서 대로 출력

console.log('value:' + element + ',  index : ' + index);    //  value : 1, index 0

});




***************** 코딩 실습 ***************

1. for()와 forEach()의 차이를 기술 하세요.

2. 차이에 대한 for()와 forEach() 코드를 작성하세요.

3. 단점에 대해 가능하다면 대안을 제시하세요.

차이점 사례

forEach()는 반복 시작 인덱스를 지정할 수 없으나 for()는 지정할 수 있다. 

for(var k=2; k < 5; k++) {...}

[1,2,3].forEach(function(el, index, values) {....})


장단점을 정리한다.  

forEach는 callback 함수를 사용할 수 있다.


********* 코딩 실습

1. forEach()를 100000번 반복하면서

- 함수 안에 코드가 없는 빈 함수 호출 
- 실행 시간을 출력하세요.

2. forEach()를 1,000,000번 반복하면서 빈 함수 호출
- 실행 시간을 출력하세요.

힌트

배열 엘리먼트에 1부터 100000까지 값 설정 

빈 함수 작성

시간 구하기 var start = Date.now();

var book = function(){};

// 1,000,000번
var arr = [];

for(var k = 0; k < 1000000; k++) {

   arr[k] = k;

}

var start = Date.now();

arr.forEach(function(el, index, all) {

book();

}, this);

console.log(Date.now() - start);


값을 가져온다. 값을 설정한다. 값을 삭제한다. 주석을 작성한다. 무슨 목적으로 쓰는 지 작성한다. 주석부터 정리. 

경험이 쌓일수록 프로세스 정리하는 것이 중요. 재사용성이 늘어남으로 




******* every()

배열 엘리먼트를 하나씩 읽어가면서 반환값이 false가 될 때 까지 콜백 함 수 호출 

콜백 함수에 엘리먼트 값, 인덱스, 전체 배열 순서로 넘겨 줌 

콜백 함수에서 false를 반환하지 않으면 디폴트로 true반환

따라서 콜백 함수에 false가 반환되는 조건만 작성해도 됨.

배열에서 false 조건이 앞에 있을 때 효율성이 높음

배열 끝까지 반복했는데 콜백 함수에서 false를 반환하지 않으면 최종적으로 every에서 true를 반환

***for문의 break문과 같음. break 처럼 사용할 수 있음.***

var value = [20, 10, 30];

var result = value.every(function(element, index, list) {

   return element > 15;

});
 
// 30을 처리하지 않음.

생각적인 측면, 접근방법 이해 



******* some() 

배열 엘리먼트를 하나씩 읽어가면서 반환값이 true가 될 때까지 콜백 함수 호출 

콜백 함수에 엘리먼트 값, 인덱스, 전체 배열 순서로 넘겨줌

콜백 함수에서 true를 반환하지 않으면 디폴트로 false반환

따라서 콜백 함수에 true가 반환되는 조건만 작성해도 됨

배열에서 true 조건이 앞에 있을 때 효율성 높음

배열 끝까지 반복했는데 콜백 함수에서 true를 반환하지 않으면 

최종적으로 some()에서 false 반환




******* filter 

콜백 함수에서 true를 반환했을 때의 엘리먼트를 배열로 묶어 반환

콜백 함수에서 false를 반환하면 최종적으로 반환하지 않음

반복해서 읽는 것과 파라미터를 넘겨주는 것은 forEach와 같음 

배열의 엘리먼트 값이 25보다 작은 값을 엘리먼트를 배열로 묶어 반환한다. 




****** map()

콜백 함수에서 반환한 값을 새로운 배열에 설정하여 반환 

반복해서 읽는 것과 파라미터를 넘겨주는 것은 forEach와 같음 

리턴값을 (반환한 값) 새로운 배열에 설정하여 반환한다.

// forEach와 map을 많이 사용한다.


******* reduce()

배열 끝까지 콜백 함수를 호출하고 콜백 함수에서 반환한 값을 반환

두번째 파라미터를 작성하면 처리가 다름

// 값을 누적할 때 많이 사용 

두번째 파라미터를 작성하지 않은 경우 

// 콜백 함수를 호출하면서 네 개의 파라미터 값을 넘겨 줌

// 직전값, 현재값, 인덱스, 배열 전체

// 처음 콜백 함수를 호출 할 때

0번 인덱스의 엘리먼트를 previous에 설정 

1번 인덱스의 엘리먼트를 current에 설정, 인덱스에 1 설정

// 두번째 콜백 함수를 호출 할 때

콜백 함수에서 반환한 값을 previous에 설정, 세번 째 엘리먼트를 current에 설정 




두번째 파라미터를 작성한 경우 

콜백 함수를 호출하면서 네 개의 파라미터 값을 넘겨 줌

직전 값, 현재 값, 인덱스, 배열 전체

처음 콜백 함수를 호출 할 때

1번 인덱스의 파라미터 값을 previous에 설정하고

0번 인덱스의 엘리먼트 값을 current에 설정

인덱스에 0 설정 



