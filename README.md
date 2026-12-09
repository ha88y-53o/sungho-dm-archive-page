# 성호 아카이브

메인 페이지와 메시지, 사진, 음성 메시지를 위한 페이지가 있는 간단한 정적 웹사이트입니다. 별도의 빌드 도구나 코딩 환경 없이 HTML과 CSS 파일을 수정하면 됩니다.

## 나중에 홈 화면 수정하기

GitHub에서 `index.html`을 열고 연필 아이콘을 눌러 수정할 수 있습니다. 제목과 설명을 바꾸거나 글과 사진을 추가한 다음 변경 사항을 커밋하면 됩니다. GitHub Pages가 켜져 있으면 수정 내용이 배포됩니다. 사진을 홈에 추가하려면 `assets/images/` 폴더에 업로드하고 다음처럼 HTML에 넣으세요.

```html
<img src="assets/images/your-photo.jpg" alt="사진에 대한 간단한 설명">
```

다른 페이지도 같은 방법으로 수정할 수 있습니다. 파일 이름은 영문 소문자와 하이픈을 사용하고, HTML의 경로와 정확히 일치시켜 주세요.

## 아카이브에 콘텐츠 추가하기

### 메시지

`messages.html`에서 안내 영역을 메시지 항목으로 바꿔 추가할 수 있습니다.

```html
<article class="archive-entry">
  <p class="eyebrow">2026 · 01</p>
  <blockquote>공유 허가를 받은 메시지를 여기에 적으세요.</blockquote>
</article>
```

### 사진

GitHub에서 **Add file → Upload files**를 선택해 사진을 업로드하고 `assets/images/` 폴더를 사용하세요. 그다음 `photos.html`에 아래와 같은 항목을 추가합니다.

```html
<figure class="photo-card">
  <img src="assets/images/your-photo.jpg" alt="사진을 설명하는 대체 텍스트">
  <figcaption>선택 캡션</figcaption>
</figure>
```

### 음성 메시지

오디오 파일을 `assets/audio/` 폴더에 업로드한 다음 `voice.html`에 플레이어를 추가합니다.

```html
<article class="audio-entry">
  <p>선택 날짜 또는 설명</p>
  <audio controls preload="none" src="assets/audio/your-recording.mp3">
    브라우저에서 오디오를 재생할 수 없습니다.
  </audio>
</article>
```

## GitHub Pages 배포

저장소에서 **Settings → Pages**를 열고 **Deploy from a branch**를 선택한 뒤 `main` 브랜치와 `/(root)` 폴더를 지정하고 저장하세요. 배포가 완료되면 같은 설정 화면에서 사이트 주소를 확인할 수 있습니다.

이 저장소와 Pages 사이트는 공개 상태입니다. 메시지, 사진, 녹음 및 개인정보는 누구나 열람하거나 복사할 수 있으므로 공유 권한이 있는 콘텐츠만 올리고 게시 전 개인정보를 확인해 주세요.
