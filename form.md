# Form

|attribute|설명|
|----|----|
|action|주소|
|method|get / post|
|data-confirm|submit시 confirm창에 띄울 메세지|
|data-before-submit|submit시에 grabForm 한 결과에 대한 assert, array 가능|
|enctype|"multipart/form-data" 지원|


## 일반적인 POST

```
<form id="formSearch" action="/url/" method="post" data-confirm="데이터를 보냅니다?" data-before-submit="func(data)">
	<input type="hidden" name="boardTypeMCD" value="1" />
	<input type="hidden" name="best" value="2" />
	<input type="hidden" name="movie[]" value="2" />
	<input type="hidden" name="movie[]" value="3" />
	<input type="hidden" name="empty" value="" />
	<input type="hidden" name="" value="" />
</form>

function func(data) {
// data = {boardTypeMCD: '1', best: '2', movie: ['2', '3']}
	if('1' == boardTypeMCD)
		return false;
	return true;
}
```

* func(data) 에는 해당 form의 데이터가 json 형태로 들어가게 되어있다
* array 형태는 name에 []을 붙이면 된다, 스프링에서는 "name[]" 으로 받게 되어 있다. -> php / jsp 모두 사용 가능한 형태이다. 다중 파일 업로드시에도 적용이 된다. "file[]" 등
* value가 비어 있거나 name이 비어있으면 쓰지 않는다.
* func가 true 이면 submit을 하고 false 이면 submit 하지 않는다
* 순서
* - 브라우저 form 체크 : input, select, textarea - required, pattern, maxlength 등등
* - 내부 form 체크 : 위와 동일한 기능을 한번더 수행함 - 체크하지 못하는 브라우저 때문에 - alert은 title 기준
* - data-confirm : data-confirm 이 있을경우 confirm으로 확인함
* - data-before-submt : 사용자의 마지막 assert

## 파일 업로드

```
<form id="formExcelUpload" method="POST" action="/upload" enctype="multipart/form-data">
	<fieldset>
		<label>엑셀파일</label>
		<input type="file" name="file" value="multiPartFileSingle" />
		<input type="submit" value="등록" class="btn_red btn-c-layout "/>
	</fieldset>
</form>
```

## Attributes

### data-before-submit
submit전의 assert 항목(들)

```javascript
<form data-beofre-submit="assert(data)">

<form data-beofre-submit="[assertFile(data), assertDate(data)]" />

function assertFile(data) {
if(!data.file1) {
	alert("Empty File Error");
	return false; // -- 더이상 assertDate를 진행하지 않고 중단
}
```

* data는 grabForm의 결과 object이다
* data를 조작할수 있다
* return이 모두 true 일때만 submit을 진행함

* input type="file" name="file" : value 값은 중요하지 않다
* 다른 hidden이나 text 등 잘 전달됨

## Form 객체

|attribute|설명|
|----|----|
|obj|JQuery 원본 Object|
|callback|요청 성공후 호출될 함수|
|data|데이터 : 자유 형식|
|list|리스트 : 자유 형식|
|resultCode|결과 코드 : 자유 형식|
|resultMessage|결과 메세지 : 자유 형식|

|method|설명|
|----|----|
|static setResultFunction|요청 성공시 받은 json을 선 처리함 success 여부 때문에 사용함|
|static / local submit|submit을 요청|
|static / local alert|form resultCode에 따른 alert 메세지|
|static / local set|하위 input.value을 설정함|
|static / local get|하위 input.value을 찾아서 리턴함|
|static / local add|하위 input.value을 생성|
|static / local remove|하위 input을 삭제|
|static / local clear|하위 input.value의 값을 없앰|
|static / local fromJson|json 객체를 현재 form에 설정함 - array 등도 모두 처리 input hidden|
|static / local toJson|json 객체로 현재 데이터를 받음|
|static / local syncTo|현재 데이터를 다른곳으로 복사함, this.fromJson -> destination.toJson 작업|
|static / local syncFrom|destination form을 현재 form으로 복사함 destination.toJson -> this.fromJson 작업|
|invoke|JQObject를 대상으로 form을 설정함|
|showAdd|결과 보여주기 함수|
|showSet|결과 보여주기 함수|
|showDebug|결과 디버깅용 함수|
|setAttr|action 등 설정|

* static / local 이란 ld.form.submit($('#formWrite')), ld.form.formWrite.submit() 으로 호출 할수 있다는것이다  
* static 함수는 첫번째 인자로 무조건 JQObject / LDFormObject 를 받아야 한다. JQObject라면 LDForm으로 변환함
* local 함수는 static으로 자신을 넘김

|getter/setter|설명|
|----|----|
|getObj|대상 JQuery Object|
|setObj|대상 JQuery Object|
|setCallback|요청 성공후 호출될 함수 지정|
|getCallback|요청 성공후 호출될 함수 리턴|
|setData|form 의 data를 설정|
|getData|form 의 data를 리턴 / null|
|setList|form 의 list를 설정|
|getList|form 의 list를 리턴 / null|
|setResultCode|form 의 resultCode를 설정 : 형태는 자유|
|getResultCode|form 의 resultCode를 리턴|
|setResultMessage|form 의 resultMessage를 설정 : 형태는 자유|
|getResultMessage|form 의 resultMessage를 리턴|

## Method

### setResultFunction

초기화에 사용 하며 공통으로 설정함, Success 구분을 위해 true / false를 꼭 리턴해야한다
크게 중요하진 않으나 편의를 위함
list / data 등을 설정 함
폼 별 설정은 구현할수 있으나 현재 사용할 이유가 없다
매개변수는 각각 자신의 전체 인스턴스, form 인스턴스, 결과 json 이다.

```javascript
LD.form.setResultFunction(function(json, form, ld) {
	form.setResultCode(json.Res);
	form.setResultMessage(json.ResultMessage);

	if(0 == json.Res) {
		if(json.data)
			form.setData(json.data);

		if(json.data && json.data.list)
			form.setList(json.data.list);
		return true;
	}

	return false;
});
```

만약 구현 한다면 다음과 같은 모양
```javascript
ld.form.formWrite.setResultFunction(function(json) {
	return true;
});
```

### setCallback

submit 이후에 불려질 함수 설정
* 매개변수는 하나 callback 함수
* callback의 매개변수는 다음과 같다
1. success : true / false 성공 실패
2. data : json 객체 전부
3. form : 호출한 form 항상 존재
4. ld : 호출한 ld null 가능
5. area : ld.area - ld.area 다 쓰려면 귀찮으니까 넣는다 null 가능
6. template : ld.template - ld.template 다 쓰려면 귀찮으니까 넣는다 null 가능

```javascript
ld.form.formWrite.setCallback(function(success, data, form, ld, area, template) {
	if(success) {
		// -- Deal data
	} else {
		if(!data) {
			// -- Network error
		} else {
			// -- setResultFunction의 결과가 false인 경우
			// -- 그냥 data를 가지고 움직이거나 하면 된다

			form.alert({
				-1: '파라메터 오류 :msg: :code:',
				-2: '그냥 에러'
			});
		}
	}
});
```

### alert

form.alert(map) : map의 key와 resultCode를 매칭시켜 value를 출력한다.
value의 :msg:, :code: 는 resultMessage, resultCode로 치환된다.
```javascript
form.alert({
	-1: '파라메터 오류 :msg: :code:',
	-2: '그냥 에러'
});
```

위 코드는 아래와 같이 동작한다
```javascript
var message = map[getResultCode()];
if(message) {
	message = message.replace(/:msg:/, getResultMessage();
	message = message.replace(/:code:/, getResultCode();
	alert(message);
} else {
	alert("메세지 지정이 잘못되었습니다.");
}
```

### set

form.set('name', value) : form의 input / select / textarea 등의 자식을 찾아서 value를 설정함
```javascript
form.set('best', 3);
```

```javascript
<input type="hidden" name="best" value="3" />
```

form.set({}) : form의 input / select / textarea 등의 자식의 찾아서 value를 설정 하거나, 없는경우 생성한다
```javascript
form.set({best: 3, newItem: 'hello'});
```

```javascript
...
<input type="hidden" name="best" value="3" />
<input type="hidden" name="newItem" value="hello" />
...
```

### get

form.get('name') : form의 input value 값을 리턴함
```javascript
var best = form.get('best');

// best = '2';
```

form.get() : form의 전체 value를 obj 형태로 리턴함 - grabForm 함수를 호출한 결과
```javascript
var obj = form.get();

/*
obj = {
	boardTypeMCD: '1',
	best: '2',
	movie: ['2', '3']
}
*/
```javascript

### add

form.add('name', value) : 없으면 생성, 있으면, 하나더 생성, array 에 많이 쓰인다. [] 이름 체크는 하지 않는다. - 사용자의 몫

```
form.add('movie[]', 'The Matrix');
form.add('movie[]', 'Ex Machina');
form.add('movie[]', 'The edge of tomorrow');
```

```javascript
...
<input type="hidden" name="movie[]" value="2" />
<input type="hidden" name="movie[]" value="3" />
<input type="hidden" name="movie[]" value="The Matrix" />
<input type="hidden" name="movie[]" value="Ex Machina" />
<input type="hidden" name="movie[]" value="The edge of tomorrow" />
...
```

### remove

form.remove('name') : 해당 input을 삭제함
<pre>
form.remove('best'); // -- isBest 삭제
form.remove('movie[]'); // -- movie[] 전체 삭제
</pre>

grabForm 시에 데이터를 가져오지 않는것이지, 실제 input은 남아 있다. (empty)

```javascript
<input type="hidden" name="boardTypeMCD" value="1" />
<input type="hidden" name="empty" value="" />
<input type="hidden" name="" value="" />
```

### clear

form.clear('name') : 해당 input의 값을 없앰, array 경우 값은 없애지만 남아 있음, -> remove를 쓰기 권함
```javascript
form.clear('best');
form.clear('movie[]');
```

```javascript
...
<input type="hidden" name="best" value="" />
<input type="hidden" name="movie[]" value="" />
<input type="hidden" name="movie[]" value="" />
<input type="hidden" name="movie[]" value="" />
...
```

## invoke
form.invoke(JQObject) : 대상 JQObject를 form의 대상으로 지정함
```javascript
var form = new LazyDuckForm();
form.invoke($(".ld-form"));

// -- 실제 작동 - form의 이름을 id로 설정
form.name = JQObject.name('id');
```

## showAdd
form.showAdd(JQArea, template);
JQArea에 Append함
* JQArea : JQArea.append 가능한 객체
* template : template({}) 가능한 underscore 템플릿
```javascript
form.showAdd(areaResult, t.templateShow);
```

## showSet
form.showSet(JQArea, template);
JQArea를 다 지우고 랜더링
* JQArea : JQArea.empty(). JQArea.html() 가능한 객체
* template : template({}) 가능한 underscore 템플릿
```javascript
form.showSet(areaResult, t.templateShow);
```

## showDebug
form.showDebug(JQArea, template);
JQArea를 다 지우고 랜더링, 데이터의 모든것을 다 리스트 하여 출력 - 초기 개발시 테스트용
* JQArea : JQArea.empty(). JQArea.html() 가능한 객체
* template : template({}) 가능한 underscore 템플릿
```javascript
form.showDebug(areaResult, t.templateShow);
```