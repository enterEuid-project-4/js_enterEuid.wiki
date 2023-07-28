
# Html,CSS
## :tada:Html
### 👍 WAI-ARIA 웹 접근성
- 웹접근성을 고려한 _Semantic MarkUp_을 적극 활용 (보조로 WAI-ARIA 속성 사용 가능)[웹접근성 컨벤션](https://github.com/lezhin/accessibility/blob/master/aria/README.md)
- ```<img> 태그 사용시 <div></div>태그로 감싸주고 사용하기```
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

## 참고

코딩 컨벤션 <br>
[토스트 코딩 컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)

HTML, CSS
[네이버 코딩 컨벤션](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)

JS
[스탠다드 JS](https://standardjs.com/readme-kokr.html)
[구글 js 스타일가이드](https://google.github.io/styleguide/jsguide.html)
[에어비앤비 js 스타일 가이드](https://github.com/ParkSB/javascript-style-guide)

