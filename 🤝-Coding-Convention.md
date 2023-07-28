
# 1.Html,CSS
## 1-1. Html
- 웹접근성을 고려한 Symantic MarkUp을 적극 활용 (보조로 WAI-ARIA 속성 사용 가능)

```<!-- X -->
<a href="#" role="button">...</a>

<!-- O -->
<button type="button">...</button>``` <br>

2. 인라인 스타일과 스크립트를 사용하지 않기
3. 웹 접근성 준수하기
4. 이미지에 alt 태그 사용
5. 페이지 단 하나의 h1(+ 하위 요소들에 적절한 헤딩 넣기)
6. 제목 및 메타 태그 사용(SEO 최적화)
7. html의 유효성을 검사
8. 이미지 및 성능 최적화 검사
### CSS
1. 미디어 쿼리 사용

2. 마진상쇄 flex 에서는 마진상쇄가 일어나지 않으니 고려하지 않아도 된다. flex가 아니라면 밑의 사항 지키기 자식 요소는 margin-top 만 사용한다. 부모 요소는 padding 으로 조절, margin 사용하지 않는다. [빈 요소](https://developer.mozilla.org/ko/docs/Glossary/Void_element)는 height , min-height , max-height 셋 중 하나를 준다.

3. 상황에 따른 적절한 단위 사용

4. rem 단위
    * 폰트사이즈, 마진, 패딩.
5. px 단위

6. 브라우저 크기 상관없이 정확히 고정된 사이즈여야 할 때.
    * border-radius, border-line
      * 백분율(%) 단위

    * 가로 비율에 따른 반응형에 사용한다.(부모 요소의 크기에 영향을 받음)
    * 이미지에 사용.
      * 너비를 주고, 세로는 auto로 하여 종횡비를 맞춰 늘어나고 줄어들게 한다.(global style에 적용되어있다.)
    * vh(viewport height) 단위
      * 세로 비율에 따른 반응형에 사용한다.(보여지는 브라우저 화면에 영향을 받음)
7. float, flex, grid
      * 주 레이아웃은 flex로 처리한다.
      * float와 grid는 사용을 지양한다.

## JS

## 참고

코딩 컨벤션 <br>
[토스트 코딩 컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)

HTML, CSS
[네이버 코딩 컨벤션](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)

JS
[스탠다드 JS](https://standardjs.com/readme-kokr.html)
[구글 js 스타일가이드](https://google.github.io/styleguide/jsguide.html)
[에어비앤비 js 스타일 가이드](https://github.com/ParkSB/javascript-style-guide)

