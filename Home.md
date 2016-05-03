
| 내용        | 결과           |
| ---- |----|
|오브젝트 명|LD|
|복제된 instance 명|ld|

* 초기 설정 등은 LD를 직접 사용
* - LD.form.setResultFunction() 등
* 복제 인스턴스 : var ld = LD.clone();
* LD만 사용해도 아무런 문제가 없다
* 구조는 다음과 같이 쓰길 권함
```javascript
// -- File LD-project.js
LD.set({'basic things'});
var ld = LD.clone(); // -- Global instance
ld.ext.add('formWrite', function(data) {} );
ld.invoke(true);
```

```javascript
// -- File each.html
<form id="formWrite" class="ld-form" action="action.html" method="post" data-confirm="Want to write?" data-before-submit="ld.ext.formWrite(data)" >
// -- include JQuery
// -- include Underscore
// -- include LD.js
// -- include LD-project.js

// -- Use!!
ld.form.formWrite.submit();
```

[[basic]] : 기본 용어 정의  
[[LD]] : Lazy Duck 객체  
[[log]] : 로그  
[[form]] : class.ld-form  
[[date]] :   
[[template]] : class.ld-template  
[[tab]] : class.ld-tab  
[[toggle]] : class.ld-toggle  
[[area]] : class.ld-area  
[[input]] : class.ld-input form에 포함되지 않는 특수한 녀석들만  
[[ext]] : 함수 설정 - 내부에서 callback 등을 대신하기 위해 사용  
[[pattern]] : input pattern 설정  
[[event]] : 이벤트에 대한 정의  
[[underscore_ext]] : underscore 추가 기능  

[[scenario]] : 예상 시나리오