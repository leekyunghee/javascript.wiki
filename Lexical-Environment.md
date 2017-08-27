실행 콘텍스트

개요

Excution Contexts 

함수의 실행 영역   (메모리에 올라가야함)

함수 코드를 실행하고 

실행 결과를 저장


실행 콘텍스트(덩어리) 처리단계

준비 단계

초기화 단계

코드 실행 단계 


www.ecma-international.org

렉시컬 환경 

자바스크립트를 오브젝트를 만나는 시점에 묶어버림을 말함

함수 실행 환경과 범위

- 구조적 환경에서 독립적으로 실행

오브젝트, 변수, 다른 함수를 참조






렉시컬 환경 구성

렉시컬 환경 생성

- function, with, try-catch 문에서 생성 

렉시컬 환경(LE) = {

환경 레코드(ER: Environment Record) : {
   sports: "농구",

   member: "5명"

},
외부 렉시컬 환경 참조(OLER: Outer Lexical Environment Reference) : {

  play: function(){},

  values: [12, 34, 56]

}


}