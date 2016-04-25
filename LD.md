# LD

라이브러리 전체 접근자

singletone 인스턴스로 하나가 생성이 된다.

## clone(prefix)
동일한 인스턴스 복제
```javascript
var sd = LD.clone('sd');
// -- sd-form 등을 사용하는 새로운 인스턴스 생성
```

## setPrefix(prefix)
prefix 설정
```javascript
LD.setPrefix('sd');
// -- sd-form 등으로 사용
```

## invoke(removeAttributes)
* removeAttributes : 파싱 이후 해당 attribute 삭제
필요 작업들을 수행함
```javascript
LD.invoke();
// -- Form, pattern, input... 등등 모두에게 명령을 내림
```