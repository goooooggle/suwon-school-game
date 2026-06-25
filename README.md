# 수원초 전학 게임 - GitHub Pages 업로드용

이 폴더는 GitHub Pages에 바로 올릴 수 있게 정리한 버전입니다.

## 들어있는 파일

- `index.html` : 실제 게임 파일
- `.nojekyll` : GitHub Pages가 파일을 그대로 서비스하게 하는 설정 파일
- `README.md` : 업로드 방법 안내

## GitHub Pages 업로드 방법

1. GitHub에 로그인합니다.
2. 새 저장소를 만듭니다.
   - Repository name 예시: `suwon-school-game`
   - Public 권장
3. 저장소에 `index.html`, `.nojekyll`, `README.md` 파일을 업로드합니다.
4. 저장소 상단의 `Settings`로 이동합니다.
5. 왼쪽 메뉴에서 `Pages`를 누릅니다.
6. `Build and deployment`에서:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
7. Save를 누릅니다.
8. 몇 분 뒤 Pages 주소가 생성됩니다.

주소 형태는 보통 아래와 같습니다.

`https://깃허브아이디.github.io/저장소이름/`

예시:

`https://tim881024.github.io/suwon-school-game/`

## QR코드 만들기

GitHub Pages 주소가 생성되면, 네이버 QR코드나 QR코드 생성 사이트에서 그 주소를 넣으면 됩니다.

친구들은 QR코드를 찍고 모바일 브라우저에서 바로 플레이하면 됩니다.

## 주의

- 모바일에서 소리는 첫 터치 이후 재생됩니다. 브라우저 정책 때문에 정상입니다.
- 파일을 수정해서 다시 올리면 GitHub Pages 반영까지 몇 분 걸릴 수 있습니다.
