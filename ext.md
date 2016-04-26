# Ext 함수 모음

### createGetterSetter
대상 Object의 prototype Getter / Setter 생성  
LazyDuckForm을 생성하기 위해 createGetterSetter를 사용. 인스턴스는 없기 때문에 prototype을 직접 사용한다.
차후에는 LD.ext.createGetterSetter 로 사용할수 있음

```javascript
LazyDuckExt.prototype.createGetterSetter(LazyDuckForm, ['callback', 'resultCode', 'resultMessage', 'data', 'list']);
```