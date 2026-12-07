---
title: "Gemini Prompt Wide Expander"
category: ["분야", "개인 프로젝트"]
role: ""
period: "2026.12.07 - 2026.12.07"
videoUrl: "https://youtu.be/E_L4KqEZ66g"
demoUrl: ""
githubUrl: "https://github.com/SungJin-Park530/chrome-gemini-prompt-expander"
summary: "크롬 브라우저에서 제미나이의 응답에 포함된 코드블럭을 편하게 보여주는 확장 프로그램입니다."
highlights:
  - "코드블럭 스티키 헤더에 기능 통합"
  - "와이드 오버레이 프리뷰"
  - "로컬 pc 다크/라이트 테마 동기화"
techStack:
  - "Chrome Extenstion"
  - "JavaScript"
  - "HTML5"
  - "CSS3"
tags: ["Chrome", "확장 프로그램"]
---
# Gemini Prompt Wide Expander

Google Gemini 웹 UI의 코드 블록에 발생하는 가로 스크롤 불편함을 해소하기 위해 제작한 개인용 Chrome 확장 프로그램입니다.  
코드 블록의 스티키(Sticky) 헤더에 **넓은 창으로 보기** 버튼을 추가하여, 긴 프롬프트나 코드를 와이드 오버레이 모달에서 자동 줄바꿈 상태로 쾌적하게 열람·수정·복사할 수 있습니다.

## 미리보기

| 추가된 버튼 | 확대 뷰어 |
| :---: | :---: |
| ![](../../assets/images/GPWE/img1.png) | ![](../../assets/images/GPWE/img2.png) |

## 주요 기능

- **스티키 헤더 버튼 통합**: 코드 블록 상단 액션 바(다운로드·복사 버튼 좌측)에 1행으로 자연스럽게 확대 버튼(`⤢`) 삽입
- **와이드 오버레이 프리뷰**: Shadow DOM으로 격리된 넓은 모달 창에 강제 줄바꿈(`pre-wrap`)을 적용해 한눈에 전체 구조 파악 가능
- **신택스 하이라이팅 유지**: 제미나이 원본 코드 블록의 언어별 강조 색상과 언어 배지(`JSON`, `JavaScript`, `Plaintext` 등)를 그대로 보존
- **인라인 편집 및 원클릭 복사**: 모달 내부에서 텍스트를 즉시 수정(`contenteditable`)한 뒤 편집된 상태 그대로 클립보드 복사 지원
- **테마 동기화 커스텀 툴팁**: 페이지의 다크/라이트 모드에 맞춰 자동 반전되는 순정 스타일 호버 툴팁 제공


## 확장 프로그램 적용 방법
1. 이 프로젝트를 내려받습니다.
2. 크롬 주소창에 아래 주소를 입력합니다.
```
chrome://extensions/
```
3. 우측 상단의 **개발자 모드**를 활성화 합니다.
4. **[압축해제된 확장 프로그램 로드]** 버튼을 클릭합니다.
5. 내려받은 이 프로젝트 폴더를 선택합니다.
6. 확장 프로그램 등록 후, 기존 제미나이 페이지를 새로고침 합니다.
7. 적용이 완료되었습니다!

## 프로젝트 구조

별도의 외부 라이브러리나 빌드 과정 없이 순수 브라우저 API만으로 동작합니다.

```text
gemini-prompt-expander/
├── manifest.json   # Manifest V3 권한 및 대상 도메인(gemini.google.com) 설정
├── content.js      # DOM 감지(MutationObserver), 버튼 주입, 와이드 모달 및 툴팁 제어
└── README.md