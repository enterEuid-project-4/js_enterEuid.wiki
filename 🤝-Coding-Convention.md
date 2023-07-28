# 네이밍 규칙
- HTML, URL, HTTP 등 공통적으로 사용되는 범용적인 약어는 모두 대문자로 사용하는 것은 유지하되, 나머지 약어는 약어 자체를 대문자로 사용하는 대신 첫 글자만 대문자로 작성하여 단어를 구분한다. <br>
예시: HTML과 URL은 대문자로 표기하며, http, api와 같은 일반적인 약어는 첫 글자만 대문자로 작성하여 Http, Api와 같이 사용한다.

- 약어를 의미를 알아볼 수 있는 정도로 최소화하기 위해 한글 발음을 로마자로 그대로 표기하지 않는다. <br>
예시: 매니저를 mgr로 약어를 사용하지 않고, 마이크로프로세서를 microp로 약어를 최소화하여 사용한다.

- 특수 문자 사용을 가급적 피하되, 필요한 경우 의미를 구분하기 위해 언더스코어(_)를 사용한다.<br>
예시: user_name, product_id와 같이 언더스코어를 사용하여 변수명을 구분한다.

- 상수 이름이나 약어 이름에 대문자를 사용하되, 2글자 이상 대문자를 연속해서 사용하지 않는다.<br>
예시: 상수 PI와 같이 대문자를 사용하며, XMLHttpRequest는 두 글자 이상 대문자를 사용하지 않는다.

- 이름을 통해 역할과 목적을 명확하게 전달할 수 있도록 간결하고 명료한 이름을 사용한다. <br>
예시: calculateArea(), validateEmail()와 같이 함수의 역할을 이름에 명확히 표현한다.

## :tada: 함수

- 함수의 역할을 쉽게 이해할 수 있도록 동사를 사용한다. <br>
예시: getUserInfo(), sendEmail()와 같이 함수의 역할을 동사로 명확히 표현한다.

- 카멜 표기법을 준수하여, 복합어 이름은 첫 번째 단어를 소문자로, 두 번째 이상의 단어 첫 글자를 대문자로 작성하여 단어를 구분한다. <br>
예시: fetchUserData(), calculateTotalAmount()와 같이 카멜 표기법을 사용한다.

- Getter, Setter 메소드의 경우 get + 멤버변수 이름, set + 멤버변수 이름 형식을 따르되, 반환값이 Boolean인 경우에는 get 조합을 사용하는 것보다 is를 사용하는 것이 더 자연스럽다.<br>
예시: 멤버변수 enabled의 Getter 메소드는 getEnabled(), Setter 메소드는 setEnabled()와 같이 사용하지만, Boolean을 반환할 시, getEnabled() 대신 isEnabled()를 사용한다.

- 이벤트 핸들러 메소드는 handle + 이벤트명 형식을 따르며, 비동기 콜백 함수인 경우에도 이러한 네이밍 규칙을 적용한다. <br>
예시: 버튼 클릭 이벤트를 처리하는 핸들러 메소드 - handleButtonClick()

## :tada: 변수

- 변수명은 길어도 좋지만 명시적으로 작성하여 한 눈에 알아볼 수 있도록 한다.<br>
예시: userAge, productName와 같이 변수명을 명시적으로 작성한다.

- 변수 이름은 명사를 사용하여 작성하되, 역할과 의미를 쉽게 파악할 수 있도록 한다.<br>
예시: emailAddress, productQuantity와 같이 변수의 역할과 의미를 담은 이름을 사용한다.

- 카멜 표기법을 준수하되, 복합어 이름은 첫 번째 단어를 소문자로 작성하고, 두 번째 이상의 단어 첫 글자를 대문자로 작성하여 단어를 구분한다.<br>
예시: userData, orderStatus와 같이 변수명을 카멜 표기법으로 작성한다.

- 변수 이름의 첫 글자로 연속된 두 개의 언더스코어(__) 기호와 달러 기호($)를 사용하지 않는다.<br>
예시: __privateVar, $specialValue와 같이 변수명의 첫 글자에 언더스코어와 달러 기호를 사용하지 않는다.

- 변수 이름은 변수의 역할과 사용 의도를 알아볼 수 있도록 간결하게 이름을 지정합니다. 임시 변수의 경우에는 한 글자 이름을 사용하는 것이 허용된다.<br>
예시: 사용자 이름을 저장하는 변수 - userName, 임시로 계산 결과를 저장하는 변수 - tempResult

# Html,CSS
## :tada:Html
### 👍 WAI-ARIA 웹 접근성
- 웹접근성을 고려한 _Semantic MarkUp_을 적극 활용 (보조로 WAI-ARIA 속성 사용 가능)[웹접근성 컨벤션](https://github.com/lezhin/accessibility/blob/master/aria/README.md)
- `<img>` 태그 사용시 `<div></div>`태그로 감싸주고 사용하기
- 이미지에 alt 태그 사용
- button 태그 적극 사용

### 👍 Html structure

![레이아웃](https://github.com/enterEuid-project-4/js_enterEuid/assets/73214037/4e25ef26-8ffc-41df-9bfe-17dd317ad86b)

![레이아웃2](https://github.com/enterEuid-project-4/js_enterEuid/assets/73214037/5d5deb9b-29f4-42f2-afa1-3b1edff34a7f)

### 👍 Class 명
- BEM 패턴 - Camel Case 중
  * Lower Camel Case <br>
    `theFirstLetterIsNotCapitalizedAndEachWordThroughoutIs`


### 👍 html 직접 적용 금지 항목
- 스크립트 (따로 모듈화하여 사용할 것)

### 👍 페이지 당 `h1` 하나 사용
- 각 페이지 사용되는 h1 제외 나머지 h2~6까지 적절히 적용

### 👍 제목 및 메타 태그 사용(SEO 최적화)

#### Metadata

`<head>` 엘리먼트의 자식 엘리먼트는 아래의 순서대로 작성하세요.

1. Charset
2. X-UA-Compatible
3. Viewport
4. Meta
5. Style
6. JavaScript
7. Title <br>
```
<meta charset="utf-8">
<meta http-equiv="X-UA-Compatible" content="ie=edge">
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,minimum-scale=1.0,user-scalable=no,target-densitydpi=medium-dpi">
<meta property="og:title" content="Hello, World!" />
<link rel="stylesheet" href="foo.css">
<script src="bar.js"></script>
<title>Hello, World!</title>
```
### 👍 검사 항목
- Html validation
- 이미지 및 성능 최적화 검사(최종)


## :tada:CSS([Tailwind](https://tailwindcss.com/docs/configuration))

### 👍 단위 사용

- `rem` 단위 [단위 변환](https://nekocalc.com/px-to-rem-converter)
    * 폰트사이즈
    * 마진
    * 패딩

- `px` 단위 
    * 그 외

- 브라우저 크기 상관없이 정확히 고정된 사이즈여야 할 때
    * border-radius, border-line
      * 백분율(%) 단위

    * 가로 비율에 따른 반응형에 사용한다.(부모 요소의 크기에 영향을 받음)
    * 이미지에 사용.
      * 너비를 주고, 세로는 auto로 하여 종횡비를 맞춰 늘어나고 줄어들게 한다.(global style에 적용되어있다.)
    * vh(viewport height) 단위
      * 세로 비율에 따른 반응형에 사용한다.(보여지는 브라우저 화면에 영향을 받음)
- float, flex, grid
      * 주 레이아웃은 `flex`로 처리한다.
      * ~~float~~와 ~~grid~~는 사용을 지양한다.
- `''` 작은따옴표 사용

# :tada: JS

JS는 **에어비앤비 js 스타일 가이드**를 주로 참고하였습니다.

## 참고

코딩 컨벤션 <br>
[토스트 코딩 컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)

HTML, CSS <br>
[네이버 코딩 컨벤션](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)

JS<br>
[스탠다드 JS](https://standardjs.com/readme-kokr.html)<br>
[구글 js 스타일가이드](https://google.github.io/styleguide/jsguide.html)<br>
[에어비앤비 js 스타일 가이드](https://github.com/ParkSB/javascript-style-guide)<br>
[블로그](https://velog.io/@cada/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%BD%94%EB%94%A9-%EB%B0%8F-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EC%BB%A8%EB%B2%A4%EC%85%98-1%ED%8E%B8)
