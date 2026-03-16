## 사용 방법
### 1. <code> 녹색 버튼으로 전체 파일 다운로드
### 2. app 폴더가 있는 곳에서(들어가지 말 것) 다음 명령어를 터미널에 입력
<pre><code>
uvicorn app.main:app --reload
</code></pre>
### 3. 크롬 익스텐션에서 클라이언트 설치 후 네이버 쇼핑에서 루모스 실행
### 4. 확인 - F12 개발자 환경 Console 창에 다음 명령어 입력 시 대체 텍스트 확인 가능
<pre><code>
document.querySelectorAll('img, [role="image"]').forEach((el, i) => {
  const text = el.alt || el.getAttribute('aria-label');
  if (text && text.length > 5) {
    console.log(`%c[분석 텍스트 확인] %c${text}`, "color: green; font-weight: bold", "color: white");
  }
});
</code></pre>
