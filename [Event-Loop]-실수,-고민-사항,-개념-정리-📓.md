
### ✒ 일반 함수를 이벤트 핸들러로 전달하여 콜백 함수를 실행할 때의 this
 
`class SubmitHandler` 의 메서드에서  
addEventListener로 일반 함수를 이벤트 핸들러로 전달하여 콜백 함수를 실행하려고 했다.  

```js
export default class SubmitHandler {
  constructor(formId, textId, classNames) {
    (... 생략)
  }

  (... 생략)
  
 addEventHandler() {
    document.getElementById(this.formId).addEventListener('submit', this.handleFormSubmit);
  }

 handleFormSubmit(e) {
    e.preventDefault();
    const parseCode = this.createParseCode(); // 콜백 함수를 호출하며 usercode를 매개변수로 전달
    parseCode.body.forEach((obj) => this.extractCallbackCode(obj, this.userCode));
    new EventLoopHandler(this.callBacks, this.classNames);
 };
```
// 이벤트 핸들러 내부의 this는 해당 이벤트 리스너가 부착된 DOM 요소를 가리키게 된다.

💥 <b>이 때 `this.createParseCode()`를 함수로 인식을 못하는 에러가 발생했다.</b>  
<i>this.parseCode is not a function at HTMLFormElement.handleFormSubmit</i>

`this`가 예상과 다른 컨텍스트(여기서는 HTMLFormElement)를 가리키고 있기 때문에 발생했다.  

JavaScript에서 this의 값은 함수가 호출되는 방식에 따라 달라지며,  
특히 이벤트 핸들러와 같이 콜백 함수에서 this의 값이 자주 예상치 않게 변할 수 있다.

🔽

```js
 handleFormSubmit = (e) => {
    e.preventDefault();
    const parseCode = this.createParseCode(); // 콜백 함수를 호출하며 usercode를 매개변수로 전달
    parseCode.body.forEach((obj) => this.extractCallbackCode(obj, this.userCode));
    new EventLoopHandler(this.callBacks, this.classNames);
 };
```

💡 <b>해결 방법: 화살표 함수 사용</b>  

화살표 함수는 자신을 포함하고 있는 외부 스코프에서 this 값을 가져온다.  

따라서, addEventListener의 콜백으로 화살표 함수를 사용하면,  
그 화살표 함수 내부의 this는 addEventListener를 호출한 스코프의 this,  
즉 SubmitHandler 인스턴스를 정확히 가리키게 된다.

<br>

### ✒ scope와 this

- <b>스코프</b>는 변수가 어디서 접근 가능한지를 결정하며, 이는 <b>코드가 작성되는 시점(선언될 때)에 결정</b>된다.  
  반면에,  
- <b>this</b> 키워드는 <b>함수가 실행될 때 결정</b>되는데, 이는 함수가 어떻게 호출되었는지에 따라 달라진다.   

  일반 함수에서 this는 기본적으로 전역 객체(브라우저에서는 window, Node.js에서는 global)를 가리키거나,  
  함수가 어떤 객체의 메소드로 호출될 경우 그 객체를 가리킨다. 

  ❗ 하지만, 화살표 함수(arrow function)에서는 this가 조금 다르게 동작한다.  

  화살표 함수는 자신을 둘러싼 외부 스코프의 this 값을 "캡처"하여 사용한다.  
  화살표 함수가 선언될 때의 this 값이 화살표 함수 내부에서 사용되는 this의 값으로 고정된다는 의미이다.  
  
  따라서 <b>화살표 함수는 실행될 때의 컨텍스트에 영향을 받지 않는다.<b> 

 <br>

### ✒ 속성의 값이 있는지 확인할 때

💥 if (parseNode[key])와 같은 조건문으로 값이 있는지 확인하려고 했다.  

그러나 이와 같은 조건문은 속성의 값이 "truthy"인지 여부를 검사하므로,  
속성의 존재 여부와는 관계없이 속성의 값에 따라 조건문이 실행이 되므로 의도와는 다르게 실행이 됐다.   
(따라서, 해당 속성이 "falsy" 값을 가지고 있더라도, 속성이 객체에 직접 정의되어 있다면 true를 반환)

💡 [hasOwnProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty)  
: 속성의 값과 관계없이, 속성의 존재 자체만을 확인한다.  

- 객체가 자신의 속성으로 지정된 속성을 갖고 있는지 여부를 반환 => return `true`  
- 그렇지 않으면 => return `false` 

이 방법은 속성이 존재하지 않는 것과 속성의 값이 "falsy"인 것  
(예: false, 0, "", null, undefined, NaN) 사이의 차이를 명확하게 구분한다.

💡💡 

<br>

### ✒ 객체의 key를 기준으로 반복(iterate)하는 방법

JavaScript에서 객체의 키를 기준으로 반복(iterate)하는 방법은 여러 가지가 있다.  

JavaScript에서 객체의 키나 값에 접근하는 방법은 여러 가지가 있으며, 각각의 방법은 다른 목적이나 사용 사례에 적합합니다.  
여기에서는 `Object.keys()`를 포함한 몇 가지 방법과 각 방법의 특징을 설명하겠습니다.  

### 1. `Object.keys()`

`Object.keys()` 메서드는 객체의 모든 열거 가능한(enumerable) 속성의 이름을 <b>문자열 배열로 반환함</b<>  
이 배열을 사용하여 객체의 각 키에 대해 반복 작업을 수행할 수 있다.  
```javascript
Object.keys(parseNode).forEach((key) => {
  // key를 사용한 작업
});
```

**👍장점**: 간단하고 명확하며, 객체의 모든 열거 가능한 키를 쉽게 얻을 수 있다.  
**👎단점**: 키만 반환하므로, 값에 접근하려면 별도로 객체에서 키를 사용해야 한다. 

### 2. `Object.values()`

`Object.values()` 메서드는 객체의 모든 열거 가능한 속성의 값들을 <b>배열로 반환함</b>  
이 방법은 키 대신 값에 집중해야 할 때 유용하다.   

```javascript
Object.values(parseNode).forEach((value) => {
  // value를 사용한 작업
});
```

**👍장점**: 값에 직접 접근할 수 있어 값 기반의 작업에 유용하다.  
**👎단점**: 해당 값의 키에 대한 정보는 제공하지 않는다.  

### 3. `Object.entries()`

`Object.entries()` 메서드는 객체의 모든 열거 가능한 속성의 <b>[키, 값] 쌍을 배열로 반환함</b>  
이 배열을 사용하여 객체의 각 속성에 대해 키와 값 모두에 접근할 수 있다.  

```javascript
Object.entries(parseNode).forEach(([key, value]) => {
  // key와 value를 사용한 작업
});
```

**👍장점**: 키와 값 모두에 동시에 접근할 수 있어 매우 유용하다.  
**👎단점**: `Object.keys()`나 `Object.values()`에 비해 약간 더 복잡할 수 있다.  

### 4. `for...in` 루프

`for...in` 루프는 객체의 모든 열거 가능한 속성을 <b>순회함</b>  
이 방법을 사용하면 객체의 키에 직접 접근할 수 있다.

```javascript
for (let key in parseNode) {
  if (parseNode.hasOwnProperty(key)) { // 객체 자신의 속성인지 확인
    // key를 사용한 작업
  }
}
```

**👍장점**: 객체의 키에 직접 접근할 수 있으며, 별도의 함수 호출 없이 사용할 수 있다.  
**👎단점**: 객체의 프로토타입 체인을 통해 상속된 속성도 순회할 수 있으므로,  
            보통 `hasOwnProperty`를 사용하여 객체 자신의 속성인지 확인하는 추가 작업이 필요하다.


