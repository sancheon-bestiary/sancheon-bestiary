# 《산천이물지》 현장 조사 노트

지역의 지형·문화·산업을 실제 생물처럼 기록한 판타지 도감, 《산천이물지》의 현장 조사 노트 사이트입니다.
이물기록 001~008호의 설정과 삽화를 한 페이지에서 볼 수 있습니다.

> **읽기 전용 공개 아카이브**입니다. 방문자는 화면에서 기록을 고칠 수 없고, 기록의 추가·수정·삭제는 산천이물지 기록자(탐험가 산천이)가 저장소에서 직접 합니다.
> 제안·보충은 [이슈로 남기기](https://github.com/sancheon-bestiary/sancheon-bestiary/issues/new?template=proposal.md)로 받습니다.

- 공개 주소: <https://sancheon-bestiary.github.io/sancheon-bestiary/>
- X: <https://x.com/sancheon_bestia> — 산천이물지 기록자 '탐험가 산천이'의 계정

## 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 현장 조사 노트 페이지. 단일 파일, 백엔드 없음 |
| `images/001.webp` ~ `images/005.webp` | 각 호의 도감 삽화(16:9 현장 노트 스프레드) |
| `draft-005.md` | 005호 「구슬달」 관찰 기록 원고 |
| `.github/ISSUE_TEMPLATE/proposal.md` | '새 이물 제보 / 설정 제의' 이슈 템플릿 |

## 수록 기록

| 호 | 지역 | 이물 | 상태 |
| --- | --- | --- | --- |
| 001 | 인천광역시 미추홀구 | 미추 | 기록완료 |
| 002 | 경기도 남양주시 광릉숲 | 크크 / 낙낙 | 기록완료 |
| 003 | 강원특별자치도 고성군 | 대무너즈 | 기록완료 |
| 004 | 경상북도 청송군 주왕산 일대 | 청이 / 송이 | 기록완료 |
| 005 | 경상남도 진주시 남강 일대 | 구슬달 | 기록완료 |
| 006 | 전북특별자치도 군산시 내항 일대 | 박대 + 물빛이 | 초안 |
| 007 | 서울특별시 성동구 | 솔기 | 아이디어 |
| 008 | 충청남도 천안시 | 호두각 | 아이디어 |

## 동작 방식

- 정적 파일만으로 동작합니다. 빌드 과정 없이 `index.html`을 열면 그대로 보입니다.
- 사이트는 **읽기 전용**입니다. 편집 버튼·입력 폼·삭제 기능이 없고, 기록 데이터는 `index.html` 안의 `DEFAULT_ENTRIES` 배열이 유일한 출처입니다.
- 삽화를 누르면 화면 가득 원본 크기로 볼 수 있습니다.
- 글꼴은 Google Fonts(Hahmlet, Nanum Pen Script, Gaegu)와 Pretendard CDN을 불러오고, 막히면 시스템 글꼴로 대체됩니다.

## 제보 · 제의와 댓글

- 헤더·상세 패널·푸터의 **이물 제보 · 제의하기** 버튼은
  `https://github.com/sancheon-bestiary/sancheon-bestiary/issues/new?template=proposal.md`로 이동합니다. GitHub 로그인이 필요합니다.
- 개별 기록에서 누르면 이슈 제목이 `[제보] 이물기록-001 미추 · 인천광역시 미추홀구`처럼 미리 채워집니다.
- 댓글은 GitHub Discussions 기반 giscus로 붙일 수 있게 코드를 준비해 두었습니다(`index.html`의 `GISCUS` 설정과 `mountComments()`).
  현재 저장소는 Discussions가 꺼져 있어(`hasDiscussionsEnabled: false`) 댓글 대신 안내 문구가 보입니다.
  - repoId: `R_kgDOWLEIEQ`
  - 켜는 순간: 저장소 Settings → Features → **Discussions** 체크 → [giscus 앱 설치](https://github.com/apps/giscus/installations/new) → Discussions에 댓글용 카테고리(예: `Reader Notes`, Announcements형) 생성 → `GISCUS.category` / `GISCUS.categoryId` 채우고 `enabled: true`.
  - 매핑은 `specific` + `data-term = "<기록번호> · <이름>"`(예: `이물기록-001 · 미추`)이라 이물마다 댓글 스레드가 분리됩니다.

## 도감 공통 작화·설정 원칙

- 16:9 구도, 중앙에 낡고 얼룩진 현장 노트를 펼쳐 놓은 구성
- 왼쪽 면: 실제 지역 지형과 닮은 지도 스케치 + 지역 표기
- 오른쪽 면: 흑백 연필·잉크 기반 사실적 생물 스케치(페이지의 60~70%) + 짧은 손글씨 메모
- 귀여운 마스코트나 흔한 용·괴물 대신, 그 지역 생태계에 실제로 있을 법한 존재로 그린다
- 지역의 마스코트, 산업, 문화, 영화, 지형을 생물 설정에 결합한다
