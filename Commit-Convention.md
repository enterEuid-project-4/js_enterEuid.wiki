# 커밋 컨벤션

## git commit -m "message" X => git commit 후 nvm 에서 메시지 작성!

## 제목은 최대 50글자까지 아래에 작성: ex) Feat: Add Key mapping  

## 본문은 아래에 작성  

## 꼬릿말은 아래에 작성: ex) Github issue #23  

## --- COMMIT END ---  
| 타입        | 설명                                         | 예시                    |
|------------|---------------------------------------------|------------------------|
| feat       | 새로운 기능 추가                             | Feat: Add Key mapping  |
| fix        | 버그 수정                                    | Fix: Handle null pointer exception  |
| refactor   | 코드 리팩토링                                 | Refactor: Improve code structure  |
| markup     | 마크업 (HTML) 변경                           | Markup: Update index.html  |
| design     | 사용자 UI 디자인 변경                        | Design: Update button styles  |
| comment    | 필요한 주석 추가 및 변경                     | Comment: Add comments to explain logic  |
| style      | 코드 형식, 세미콜론 추가 등 스타일 변경        | Style: Format code according to style guide  |
| docs       | 문서 수정                                    | Docs: Update README with new instructions  |
| test       | 테스트 코드 추가, 수정, 삭제                  | Test: Add unit tests for authentication  |
| chore      | 빌드 스크립트 수정, 패키지 매니저 변경 등     | Chore: Update dependencies  |
| init       | 초기 생성                                    | Init: Create new project  |
| rename     | 파일 혹은 폴더명 수정 또는 이동 작업         | Rename: Rename utils.py to helpers.py  |
| remove     | 파일 삭제                                    | Remove: Delete obsolete file  |

꼬리말 (Optional):
- Fixes: 아직 해결되지 않은 이슈 수정 중일 때 사용
- Resolves: 이슈 해결 시 사용
- Ref: 참고할 이슈가 있을 때 사용
- Related to: 해당 커밋과 관련된 이슈번호 (아직 해결되지 않은 경우)

예시:
Fixes: #47 Related to: #32, #21
