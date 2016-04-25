# Pattern
input text의 pattern을 만들어줌

```
<input type="text" class="ldp-email" />
```

```
<input type="text" pattern="email 정규 표현식" />
```

|method|내용|
|----|----|
|add|패턴 추가|
|set|패턴 변경|
|setPrefix|ldp 를 다른 문자열로 변경|
|invoke|class pattern을 수행함|

|class|내용|
|----|----|
|ldp-email|이메일 패턴|
|ldp-mdn|전화번호 패턴|

## Method

### add
새로운 패턴을 추가함, 정규 표현식은 " 혹은 / 로 바뀔수 있음
```
LD.pattern.add(name, "Regex Expression");
ld.pattern.add(name, "Regex Expression");
```

* LD.pattern은 global 설정, 생성되는 instance마다 해당 내용을 다 복제함
* 프로젝트 기본 설정시 LD.pattern을 사용하는걸 권함

### set
기존 패턴을 변경함
```
LD.pattern.set(name, "Regex Expression");
ld.pattern.set(name, "Regex Expression");
```

### prefix
class prefix를 변경함
```
LD.pattern.setPrefix("sd");
ld.pattern.setPrefix("sd");

<input type="text" class="sd-email" />
```

### invoke
class -> pattern 변경을 수행함
```
LD.pattern.invoke(true);
ld.pattern.invoke(true);

매개변수 파싱한 class를 지울지 여부 : class remove
pattern으로 변한 다음 class가 없어짐
```