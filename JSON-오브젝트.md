* JSON 

http://json.org 

String, Number와 같은 빌트인 오브젝트

new 연산자로 인스턴스 생성 불가   // 함수임. 메소드 아님 JSON.Parse // 프로토타입이 없음.

자바스크립트 값 타입 지원 

다른 언어에서도 사용하므로 완전하에 같지는 않음.  문자열 이므로 가볍다.   // client 와 server간 json을 사용함

반드시 값 타입의 일치 여부 확인 필요 

* JSON 주요 기능 

- 데이터 송수신 상호간의 데이터 변환 기준

- 오브젝트가 아닌 텍스트 형태이므로 송수신 속도가 빠름

- XML에서 JSON으로 대체

MIME 
application/json


******** parse()

JSON 형태의 문자열을 자바스크립트 값 타입으로 변환 

인스턴스 생성 불가

* 변환 작성 방법

- object 위치에 JSON오브젝트 작성

- 첫번째 파라미터에 변환할 때 데이터 지정

- 두번째 파라미터에 변환을 완료한 후 호출할 함수 작성

[

{book : "yes24"},

{book: "kyobo"}

]

parse error 발생.




""

[

{"book" : ""},

{"book": ""} 을 써야함 

]

"" 

서버에서 큰 따옴표 안에 넣게 되어 있음.


parse 함수에서 ""를 제거 함. 


- 숫자값 제약

16진수 사용 불가. 10진수 사용

0123과 같이 첫 자리에 0 사용 불가

지수 사용 불가

- 큰 따옴표 사용 


// 문자열 타입 "123"을 Number 타입으로 변환

var result = JSON.parse("123");

console.log(result); // 123

console.log(typeof result) // number



// 문자열 null를 Null 타입으로 변환

"NULL"과 같이 대문자 사용 불가. 소문자 사용

console.log(JSON.parse("null");


변수 이름을 쓸 수 없다. // 변수 자체를 문자열로 보기 때문에 

// 자바스크립트는 프로퍼티 이름인 sports에 따옴표를 사용하지 않으나 

// 다른곳에서 보내 줄 때에는 따옴표를 사용해야 한다. 

var result = JSON.parse('{"sports": "soccer"}');

for (var name in result) {

    console.log('name: '+ name +', value:'+ result[name]);

}

var result = JSON.parse(
function(key, value) {

};
) // 함수를 사용 함 // 잘 사용하지는 않음 



// 2017년 08월 13일 

* parse()

숫자값 제약 : 소수점 아래에 숫자 작성 16진수 사용 불가 10진수 사용 

첫 자리에 0 사용 불가 

자바스크립트 타입을 문자열로 변환해서 서버로 보낸다 // JSON으로 변환 //

큰 따옴표 사용 

// 문자열 "[]"를 배열 오브젝트로 변환 작은따옴표, 큰따옴표 사용 가능 

console.log(Array.isArray(JSON.parse("[]"));


* Object 타입으로 변환

// 자바스크립트 프로퍼티 이름인 "sports"에 따옴표를 사용하지 않으나 

// 다른곳에서 보내줄 때는 따옴표를 사용해야한다. 

// var result = JSON.parse({"sports": "soccer"});

* 프로퍼티 이름에서 큰 따옴표를 제거하는 것 stringify()

파싱 대상 문자열에서 에러가 발생할 수 있으므로 try ~ catch문 사용 필수 


클라이언트에서 서버 stringify()

서버에서 클라이언트로 parse()




stringify()

자바스크립트 형태를 json형태의 문자열로 반환      // 문자열로 반환 // 


두번째 파라미터에 함수를 작성한 형태 

var result = JSON.stringify({sports: "soccer", player: "55"}, function(key, value) {
           
           return key === 'player' ? 1 : value;

    }

};

함수에서 반환된 값을 프로퍼티 값으로 사용 