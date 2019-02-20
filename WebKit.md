[WebKitIDL](https://trac.webkit.org/wiki/WebKitIDL)

### Overview

* WebCore 가 어떻게 외부 언어(JavaScriptCore)와 바인딩 되는지 정의함.
* WebCore 인터페이스를 외부 언어에 노출 시키기 위함.
* 구현상 이슈로 Web IDL spec 과 WebKit IDL 이 다른 부분이 있음.

### Basics of IDL

```
module core {
    [
        CustomToJSObject
    ] interface Node { // Node "interface" 정의
        const unsigned short ELEMENT_NODE = 1; // "constant"
        attribute Node parentNode; // "attribute"
        [TreatReturnedNullStringAs=Null] attribute DOMString nodeName; // "attribute"
        [Custom] Node appendChild([CustomReturn] Node newChild);
        void addEventListener(DOMString type, EventListener listener, optional boolean useCapture); // type, listener, userCapture are "parameter"
// [CustomToJSObject], [TreatReturnedNullStringAs=Null], [Custom], [CustomReturn] - "IDL attribute"
    };
}
```

Web IDL 에서는..
* method 는 operation 임.
* attribute 와 parameter 를 구분하지 않고, 모두 attribute 임.

키포인트
* IDL 파일은 바인딩 코드가 어떻게 생성되는지 제어.
* IDL attribute 를 통해, 더 상세하게 제어할 수 있음.
* 90 이상의 IDL attribute 와 규칙(role)은 이후 설명함.
* IDL attribute 는  interface, method, attribute, parameter 에 기술할 수 있음.

IDL 템플릿
```
module MODULE_NAME {
    [
        IDL_ATTRIBUTE_ON_INTERFACE1, // 아래 정의하는 인터페이스에 대한 idl attribute
        IDL_ATTRIBUTE_ON_INTERFACE2,
        ...
    ] interface INTERFACE_NAME {
        const unsigned long value = 12345;
        // 속성에 대한 idl attribute
        [IDL_ATTRIBUTE_ON_ATTRIBUTE1, IDL_ATTRIBUTE_ON_ATTRIBUTE2, ...] attribute Node node;
        // 메소드, 파라미터에 대한 idl attribute
        [IDL_ATTRIBUTE_ON_METHOD1, IDL_ATTRIBUTE_ON_METHOD2, ...] void func([IDL_ATTRIBUTE_ON_PARAMETER1, IDL_ATTRIBUTE_ON_PARAMETER2, ...] int param, ...);
    };
}
```
인터페이스에 대한 idl attribute 가 없는 경우.
```
module MODULE_NAME {
    interface INTERFACE_NAME {
        const unsigned long value = 12345;
        [IDL_ATTRIBUTE_ON_ATTRIBUTE1, IDL_ATTRIBUTE_ON_ATTRIBUTE2, ...] attribute Node node;
        [IDL_ATTRIBUTE_ON_METHOD1, IDL_ATTRIBUTE_ON_METHOD2, ...] void func([IDL_ATTRIBUTE_ON_PARAMETER1, IDL_ATTRIBUTE_ON_PARAMETER2, ...] int param, ...);
    };
}
```

### IDL attribute checker 

IDL 파일에 attribute 오타 때문에 버그가 많았음. IDL attribute 가 code generator 에 구현되어 있어함. 

attribute 가 구현되어 있지 않으면, webkit build 가 실패함.

속성들 `WebCore/bindings/scripts/IDLAttributes.txt` 에 있음.

attribute 추가하는 방법
- `WebCore/bindings/scripts/IDLAttributes.txt` 에 속성 추가.
- 설명 추가.
- `run-bindings-tests` 에 테스트케이스 추가.
  - `WebCore/bindings/scripts/test/*.idl` 에 파일 추가
  - `$ ./Tools/Scripts/run-bindings-tests --reset-results`, `--reset-results` 옵션으로 테스트 결과 리셋.

### run-bindings-tests

`Tools/Scripts/run-bindings-tests tests` - IDL attribute 테스트
- `WebCore/bindings/scripts/test/*.idl` 을 읽어서,
- 바인딩 코드 생성 `WebCore/bindings/scripts/test/{JS,ObjC,GObject,CPP}/*`

예)
`WebCore/bindings/scripts/test/TestObj.idl` 를 읽어서,

`WebCore/bindings/scripts/test/JS/JSTestObj.h`, `WebCore/bindings/scripts/test/JS/JSTestObj.cpp` 생성.

### Where is the bindings code generated?

* IDL 파일이 변경되면 다시 빌드됨.
* 코드 생성은 webkit build 단계에서 앞쪽에서 수행됨. (1분안에 성생된 코드를 볼 수 있음)

xxx.idl 의 릴리즈 빌드일 경우, 아래와 같이 생성됨.
```
// JavaScriptCore
WebKitBuild/Release/DerivedSources/WebCore/JSXXX.h
WebKitBuild/Release/DerivedSources/WebCore/JSXXX.cpp
```

### Basic naming rules of IDL attributes

* 이름은 가능하면 Web IDL 스펙에 맞춰야함.
* JavaScriptCore-specific IDL attribute 는 `JS` 로 시작함.
  * 그외 ObjC, GObject, CPP 등 각 바인딩 별로 prefix 가 다름.
* 커스텀 바인딩을 위한 속성은 `Custom` 으로 시작함.

### IDL attributes

(i), (m), (a), (p) 표기
- 주어진 IDL attribute 가 interface, method, attribute, parameter 에 쓰일 수 있음을 의미.

예) (a,p) 는 속성이 attribute, parameter 에 쓰일 수 있음.

#### `[TreatNullAs](a,p)`

* The spec of TreatNullAs (Note: The WebKit behavior explained below is different from the spec)
​
* The spec of TreatUndefinedAs (Note: The WebKit behavior explained below is different from the spec)
-> [drop 됨.](https://trac.webkit.org/wiki/WebKitIDL#TreatNullAs)

요약 : JavaScript null 혹은 undefined 가 DOMString attribute 이나 parameter 로 전달될 때의 행위 제어.

사용법 : `[TreatNullAs=NullString] or [TreatUndefinedAs=NullString]`
```
[TreatNullAs=NullString] attribute DOMString str;
void func([TreatNullAs=NullString, TreatUndefinedAs=NullString] DOMString str);
```

`[TreatNullAs=NullString]` : JavaScript null 이 속성이나 파라미터로 넘어올 때, WebKit null string 으로 변환 (String::IsEmpty() and String::IsNull() will return true). 

기술하지 않으면, WebKit string "null" 이 넘어옴. (null 이라는 문자열)

`TreatUndefinedAs=NullString]` : JavaScript undefined 가 속성이나 파라미터로 넘어올 때, WebKit null string 으로 변환.

각각 Web IDL 스펙에서 `[TreatNullAs=EmptyString]`, `[TreatUndefinedAs=EmptyString]` 로 대응됨. 

현재는 따로 사용할 수 없고, `[TreatNullAs=NullString, TreatUndefinedAs=NullString]` 처럼 같이 사용해야 함.

#### `[TreatReturnedNullStringAs](m,a)`

요약 : WebCore 구현에서 WebKit null string 이 넘어오는 경우 제어.

사용법 : `[TreatReturnedNullStringAs=Undefined]`, DOMString value 를 리턴하는 DOMString attributes or methods 에 기술.

```
[TreatReturnedNullStringAs= Undefined] attribute DOMString str;
[TreatReturnedNullStringAs=Undefined] DOMString func();
```

`[TreatReturnedNullStringAs=Undefined]` 는 리턴된 DOMString 이 WebKit null string 일 때, JS 에 undefined 가 넘어가도록 함.

기술하지 않으면, 빈 문자열이 넘어감.

#### `[Default](p)`

요약 : `[Default]` 는 optional parameter 의 default 값을 기술하도록 함. overload 없이 WebCore 구현이 간결해짐.

표준 : `[Default=NullString]` -> `type identifier = default`, `optional DOMString? str = null`

사용법 : `[Default=Undefined] or [Default=NullString]`. `[Default=Undefined]` 는 모든 optional parameter 에 쓰일 수 있음. `[Default=NullString]` 는 DOMString parameter 에만 사용.

```
interface HTMLFoo {
    void func1(int a, int b, optional int c, optional int d);
    void func2(int a, int b, [Default=Undefined] optional int c);
    void func3(int a, int b, [Default=Undefined] optional DOMString c, [Default=NullString] optional DOMString d);
};
```

표준 Web IDL optional qualifier 로 표기된 parameter 는 optional 임. JavaScript 는 parameter 를 생략할 수 있음.
명확하게, parameter X 가 optional 이면, 이후의 parameter 도 optional 로 표기하는 것이 좋음.

`optional` 만 사용하는 것과, `[Default=Undefined] optional` 로 사용하는 것의 차이는, WebCore 구현이 overloaded method 를 갖는지 갖지 않는지의 차이임. (아래 설명)

예) `func1(...)`
JS `func1(100, 200)` 호출 -> WebCore `HTMLFoo::func1(int a, int b)` 호출.

`func1(100, 200, 300)` 호출 -> WebCore `HTMLFoo::func1(int a, int b, int c)` 호출.

overloaded methods 가 있으면, optional 을 사용할 수 있다.

예) `func2(...)`

JS `func2(100, 200)` 호출, `func2(100, 200, undefined)` 로 호출한 것과 동일 -> WebCore `HTMLFoo::func2(int a, int b, int c)` 가 호출됨. (100, 200, 0)

JS undefined 는 0 으로 변환됨. (value conversion rule in the Web IDL spec)

`[Default=Undefined], [Default=NullString]` 둘은 파라미터 타입이 DOMString 일 경우만 차이가 난다.
* DOMString 에 `[Default=Undefined]` 를 사용하면, "undefined" 문자열이 넘어옴. `[Default=NullString]` 를 사용하면, WebKit null string 이 넘어옴.

예) 

JS `func3(100, 200)` 호출 -> WebCore `HTMLFoo::func3(int a, int b, String c, String d)` 호출. (100, 200, "undefined", WebKit null string), d.IsEmpty() and d.IsNull() return true.

#### `[Clamp](a,p)`

* [The spec of Clamp](https://www.w3.org/TR/2012/CR-WebIDL-20120419/#Clamp)

요약 : ECMAScript Number 가 IDL type 으로 변환시, 범위가 넘어가는 값에 대해 modulo operation 을 사용하기 보다는 유효한 범위의 값으로 고정하기 위함. (ToInt32, ToUint32, etc)

사용법 : MUST NOT appear on read only attribute, integer type 이 아닌 멤버(attribute, operation argument, dictionary member)

writable attributes 에 기술될 수 있음.
```
interface XXX {
        [Clamp] attribute unsigned short attributeName;
    };
```

```
interface GraphicsContext {
    void setColor(octet red, octet green, octet blue);
    void setColorClamped([Clamp] octet red, [Clamp] octet green, [Clamp] octet blue);
};
```

