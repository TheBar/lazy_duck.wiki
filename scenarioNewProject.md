# 새 프로젝트 시나리오

```javascript
// -- File LD-project.js
LD.set({'basic things'});
var ld = null;
$(function() {
	LD.clone(); // -- Global instance
	ld.ext.add('extentionFunction', function(data) {} );
	ld.invoke(true);
});
```

```javascript
// -- File each.html
<form id="formWrite" class="ld-form" action="action.html" method="post" data-confirm="Want to write?" data-before-submit="ld.ext.formWrite(data)" >
// -- include JQuery
// -- include Underscore
// -- include LD.js (모듈화 한다면 ext가 가장 먼저)
// -- include LD-project.js

// -- Use!!
ld.form.formWrite.setCallback(function(success, data, form, ld, a, t) {
	form.show(a.areaResult, t.templateShow);
}, false);

ld.form.formWrite.submit();
```