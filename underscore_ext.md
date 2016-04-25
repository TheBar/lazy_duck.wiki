# Underscore 확장 기능

## 템플릿 강화
attribute는 templating이 끝난후 후처리를 하는것이다.  
처리후 attribute는 삭제됨  

### attribute data-if="(expression)"
* templating 이 끝난후 data-if 가 있는 tag들을 모두 찾는다
* eval(expression) == false -> remove tag
* 아래 테그는 삭제됨

```
<img src="/img/" data-if="false" />
```

### attribute data-add-class="expression, className"
* templating 이 끝난후 data-add-class 가 있는 tag들을 모두 찾는다
* eval(expression) == true -> this.addClass(className)
```
<img src="/img" data-add-class="true, on" />

<img src="/img" class="on" />
```