# Event
일어나는 이벤트에 대하여 trigger를 할수 있다.
이벤트는 원본 객체의 작업이 모두 끝나고 난후에 통지 받는것이다. 중요 작업은 해당 객체에서 해야한다.
이곳은 연계 이벤트를 지정하는 성격이 강하다.

## Methods

### afterSubmitOnce
특정 form이 모두 submit 된 후에 다음 동작을 지정함
```javascript
ld.event.afterSubmitOnce(['formOne', 'formTwo'], ld.ext.showSelect);
ld.event.afterSubmitOnce(formOne, ld.ext.showSelect);
ld.event.afterSubmitOnce(formOne, function({form}, ld) {
	var dataOne = ld.form.formOne.getResult();
	var dataTwo = form.formTwo.getResult();
});
```

### onSubmit
특정 form에 대한 submit 결과를 지정, onSubmit은 form에서 기본적으로 하나를 지정한다.  
event의 onSubmit은 form과 별개로 form.onSubmit이 끝난후에 통지 받는 이벤트 이다.

```javascript
ld.event.onSubmit('formOne', ld.ext.showSelect);
ld.event.onSubmit(['formOne', 'formTwo'], ld.ext.showSelect);
ld.event.onSubmit(['formOne', 'formTwo'], function(result, form, ld) {
	// -- formOne일때 결과값, formTwo 일때 결과값 - 각각 실행되기 때문에 각각의 result를 보내준다
});
```