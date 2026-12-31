# SDSLAB 홈페이지 (뼈대)

국립공주대학교 반도체소자시스템연구실 홈페이지. Astro 로 만든 정적 사이트이며 GitHub Pages 에 게시한다.

- 주소: https://sdslab-knu.github.io
- `main` 가지에 올리면 GitHub Actions 가 자동으로 빌드하고 게시한다(`.github/workflows/deploy.yml`).

## 고치는 곳
| 고칠 것 | 파일 |
|---|---|
| 연구실 이름, 주소, 첫 화면 문구, 메뉴 | `src/data/site.json` |
| 연구 분야, 연구 범위 | `src/data/research.json`, `src/data/scope.json` |
| 과제, 논문 | `src/data/projects.json`, `src/data/publications.json` |
| 구성원 | `src/data/members.json` |
| 모집 안내(팝업과 Join 쪽이 함께 씀) | `src/data/recruit.json` |
| 활동 | `src/data/activities.json` |
| 장비, 소프트웨어 | `src/data/resources.json` |
| 색, 모서리, 영문 글꼴 | `src/styles/tokens.css` (기본 톤은 `site.json` 의 `theme`) |
| 화면 배치 | `src/pages/*.astro`, `src/layouts/Base.astro`, `src/styles/global.css` |

- 대괄호 `[ ... ]` 로 적힌 글과 「사진 자리」는 아직 받지 못한 내용이다.
- 모집 안내 팝업은 「Join」, 「대학원 진학 안내」, 「모집 안내 보기」를 누르면 열린다.
- `recruit.json` 의 `benefits.draft` 는 확인 전 초안이라 화면에 나오지 않는다. 확인되면 `benefits.items` 에 옮겨 적는다.
- 화면 오른쪽 아래 「색 보기」는 색을 정할 때까지만 쓴다.
- 색을 정한 뒤 `site.json` 에서 `theme` 을 고르고 `themePicker` 를 `false` 로 바꾼다.
- 뼈대인 동안은 `site.json` 의 `noindex` 가 `true` 라서 검색에 나오지 않게 요청한다. 내용을 채워 정식으로 열 때 `false` 로 바꾼다.
- 이 저장소는 공개 저장소다. 올린 사진과 이름은 지운 뒤에도 변경 이력에 남는다. 본인 동의를 받은 것만 올린다.

## 내 컴퓨터에서 보기 (Node.js 22.23 이상)
```
npm install
npm run dev
```

## 글꼴과 로고
- Pretendard, Jost: SIL Open Font License 1.1 (`public/fonts/` 에 라이선스 글 포함)
- Pretendard 는 나눠 받는 판(조각 92개, `public/fonts/pretendard/`, 규칙은 `src/styles/pretendard.css`)을 써서 화면에 쓰인 글자가 든 조각만 내려받는다.
- 대학 로고는 모양과 색을 바꾸지 않고 쓴다.
