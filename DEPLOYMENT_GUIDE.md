# 🚀 메모장 앱 무료 배포 가이드

이 프로젝트를 무료로 배포하는 여러 방법을 안내합니다.

## 📋 배포 옵션 비교

| 플랫폼 | 난이도 | 속도 | 커스텀 도메인 | 추천도 |
|--------|--------|------|---------------|--------|
| **Netlify** | ⭐ 매우 쉬움 | 빠름 | ✅ 무료 | ⭐⭐⭐⭐⭐ |
| **Vercel** | ⭐ 매우 쉬움 | 매우 빠름 | ✅ 무료 | ⭐⭐⭐⭐⭐ |
| **GitHub Pages** | ⭐⭐ 쉬움 | 보통 | ✅ 무료 | ⭐⭐⭐⭐ |
| **Cloudflare Pages** | ⭐⭐ 쉬움 | 매우 빠름 | ✅ 무료 | ⭐⭐⭐⭐ |

---

## 🎯 방법 1: Netlify (가장 추천! 드래그 앤 드롭)

### 장점
- 가장 간단한 방법 (코딩 지식 불필요)
- 드래그 앤 드롭으로 즉시 배포
- 자동 HTTPS
- 무료 커스텀 도메인

### 단계별 가이드

1. **Netlify 가입**
   - https://www.netlify.com 접속
   - "Sign up" 클릭 (GitHub, Google, Email 중 선택)

2. **배포하기**
   - 대시보드에서 "Add new site" → "Deploy manually" 클릭
   - `memo-app.html` 파일을 드래그 앤 드롭
   - 파일명을 `index.html`로 변경 (Netlify는 기본적으로 index.html을 찾음)

3. **완료!**
   - 몇 초 후 배포 완료
   - `https://랜덤이름.netlify.app` 형태의 URL 제공
   - "Site settings" → "Change site name"에서 URL 변경 가능

---

## 🎯 방법 2: Vercel (두 번째 추천!)

### 장점
- 매우 빠른 속도
- 간단한 배포
- 자동 HTTPS

### 단계별 가이드

1. **Vercel 가입**
   - https://vercel.com 접속
   - "Sign Up" 클릭 (GitHub 계정 권장)

2. **배포하기**
   - 대시보드에서 "Add New..." → "Project" 클릭
   - "Import Git Repository" 또는 "Deploy" 클릭
   - 파일을 드래그 앤 드롭하거나 GitHub 연동

3. **완료!**
   - `https://랜덤이름.vercel.app` 형태의 URL 제공

---

## 🎯 방법 3: GitHub Pages (Git 사용자에게 추천)

### 장점
- GitHub과 통합
- 무료
- 버전 관리 가능

### 단계별 가이드

1. **GitHub 저장소 생성**
   ```bash
   # Git이 설치되어 있다면
   git init
   git add memo-app.html
   git commit -m "Initial commit"
   ```

2. **GitHub에 업로드**
   - https://github.com 접속
   - 새 저장소 생성 (New repository)
   - 저장소 이름 입력 (예: cute-memo-app)
   - "Create repository" 클릭
   - 업로드 방법 선택:
     - 방법 A: 웹에서 직접 업로드 (Upload files)
     - 방법 B: Git 명령어 사용

3. **GitHub Pages 활성화**
   - 저장소 페이지에서 "Settings" 클릭
   - 왼쪽 메뉴에서 "Pages" 클릭
   - Source에서 "main" 브랜치 선택
   - Save 클릭

4. **완료!**
   - 몇 분 후 `https://사용자이름.github.io/저장소이름` 형태의 URL 제공
   - 파일명이 `memo-app.html`이면 `index.html`로 변경하거나
   - URL에 `/memo-app.html`을 추가해서 접속

---

## 🎯 방법 4: Cloudflare Pages

### 장점
- 매우 빠른 CDN
- 무료
- 자동 HTTPS

### 단계별 가이드

1. **Cloudflare 가입**
   - https://pages.cloudflare.com 접속
   - "Sign up" 클릭

2. **배포하기**
   - "Create a project" 클릭
   - "Upload assets" 선택
   - 파일 업로드

3. **완료!**
   - `https://랜덤이름.pages.dev` 형태의 URL 제공

---

## 📝 배포 전 체크리스트

- [ ] 파일명을 `index.html`로 변경 (선택사항, URL에 파일명 포함 가능)
- [ ] 로컬에서 테스트 완료
- [ ] 모든 기능이 정상 작동하는지 확인

---

## 🔧 파일명 변경이 필요한 경우

Netlify나 Vercel을 사용할 때는 `memo-app.html`을 `index.html`로 변경하는 것이 좋습니다.
이렇게 하면 루트 URL로 바로 접속할 수 있습니다.

---

## 💡 추가 팁

1. **커스텀 도메인**: 모든 플랫폼에서 무료로 커스텀 도메인 연결 가능
2. **자동 배포**: GitHub과 연동하면 코드 푸시 시 자동 배포
3. **HTTPS**: 모든 플랫폼에서 자동으로 HTTPS 제공

---

## 🆘 문제 해결

### 문제: 페이지가 표시되지 않음
- 해결: 파일명을 `index.html`로 변경
- 또는 URL에 `/memo-app.html` 추가

### 문제: 스타일이 적용되지 않음
- 해결: CDN 링크가 정상 작동하는지 확인 (인터넷 연결 필요)

---

## 🎉 추천 순서

1. **처음 배포하는 경우**: Netlify (가장 쉬움)
2. **GitHub 사용자**: GitHub Pages
3. **최고 속도 원함**: Vercel 또는 Cloudflare Pages

