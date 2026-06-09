# 경남 우리말 가꿈이 동아리 홈페이지

경남 우리말 가꿈이 동아리 활동을 소개하기 위한 정적 홈페이지입니다.  
HTML, CSS, JavaScript만 사용해 GitHub Pages에 바로 배포할 수 있습니다.

## 파일 구성

```text
gn-urimal-gakkumi-homepage/
├── index.html
├── styles.css
├── script.js
├── assets/
│   ├── og-image.svg
│   └── pattern.svg
└── README.md
```

## 수정해야 할 부분

1. `index.html`의 참여 문의 영역에서 `example@example.com`을 실제 전자우편 주소로 바꾸세요.
2. `index.html`의 일정 문구를 실제 운영 일정에 맞게 수정하세요.
3. 필요하면 기관명, 신청 링크, 사진, 활동 결과물 링크를 추가하세요.

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만듭니다.
2. 이 폴더의 파일을 저장소 최상위에 올립니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 Source를 **Deploy from a branch**로 선택합니다.
5. Branch를 `main`, Folder를 `/root`로 설정한 뒤 저장합니다.
6. 잠시 뒤 표시되는 주소로 접속하면 홈페이지를 볼 수 있습니다.

## 디자인 특징

- 반응형 레이아웃
- 모바일 메뉴
- 카드형 Bento Grid 구성
- 부드러운 스크롤 등장 효과
- 접근성을 고려한 본문 바로가기와 `prefers-reduced-motion` 대응
