# 황준원 · 김현주 모바일 청첩장

빌드 과정 없이 이 폴더가 곧 사이트입니다. GitHub Pages: `main` / `(root)`

사이트 주소: https://wedding.arens.is/ (GitHub Pages 커스텀 도메인)

**`CNAME` 파일은 지우지 마세요.** 이 파일이 도메인 설정입니다. force push로 올린 내용에 `CNAME`이 없으면 도메인 연결이 풀립니다.

## 올리기

```
git init -b main
git config core.autocrlf false
git config core.filemode false
git add .
git commit -m "모바일 청첩장"
git remote add origin https://github.com/arensis-julia/wedding.git
git push -u origin main --force
```

## 고친 뒤 다시 올리기

커밋은 항상 하나만 유지합니다.

```
git add .
git commit --amend -m "모바일 청첩장"
git push --force
```

## 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 페이지 전체(글·스타일·동작) |
| `img/cover.jpg` | 커버 |
| `img/share.jpg` | 카카오톡 등 링크 미리보기 카드 이미지 (1200×630) |
| `img/gallery/` | 갤러리 50장 |
| `img/full/` | 확대용 50장 (열 때 한 장씩) |
| `img/intro/` | 신랑·신부 소개 2장 |
| `audio/bgm.mp3` | 배경음악 (재생할 때 받음) |
| `.nojekyll` | GitHub가 가공하지 않게 하는 빈 파일 |
| `rsvp-…/index.html` | 참석 여부 모아 보기. 신랑·신부 구글 계정으로 로그인해야 보이며, 주소는 따로 보관(여기에 적지 않음) |
| `CNAME` | 커스텀 도메인 `wedding.arens.is` (한 줄) |

## 참석 여부

Firestore `wedding-a4eff` 프로젝트의 `rsvp` 컬렉션에 쌓입니다. Firebase 콘솔에서 확인하세요.

- 사람마다 문서 하나. 한 폰에서 '다른 분도 전하기'로 여러 명이 보내면 문서가 따로 생깁니다.
- 고쳐 보내면 그 사람의 문서를 덮어씁니다.
- 불참은 `attending: false`, `count: 1`. **인원 합계는 `attending: true`인 문서만 더하세요.**

## 수정

`index.html`은 빌드 산출물입니다. 직접 고쳐도 동작하지만 다음에 다시 뽑으면 덮어써집니다.
카카오톡 미리보기는 한 번 보낸 주소를 캐시하므로, 바꾼 뒤에는 카카오 개발자 사이트의 공유 디버거에서 캐시를 지워야 새 카드가 뜹니다.
