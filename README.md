# AIWORK · 검색 비교

**검색은 한 번. 비교는 네 곳.**  
윈도우 노트북에서 Git으로 내려받아 바로 실행하는 실습 예제입니다. 네이버, Google, Bing, DuckDuckGo의 결과를 각각 새 탭에서 비교합니다.

## 윈도우에서 Git으로 내려받기

Git이 없다면 PowerShell에서 `winget install --id Git.Git -e`로 설치한 뒤 PowerShell을 다시 엽니다. 이미 설치되어 있으면 건너뜁니다. 아래 명령은 **로컬 PowerShell에서 한 줄씩** 실행하세요.

```powershell
New-Item -ItemType Directory -Path 'C:\GIT' -Force
Set-Location 'C:\GIT'
git clone https://github.com/cakecnc/search-compare.git
Set-Location '.\search-compare'
Start-Process '.\index.html'
```

- 폴더 생성 권한이 없으면 첫 두 줄의 경로를 모두 `"$HOME\GIT"`로 바꾸세요.
- 이미 내려받았다면 다시 복제하지 말고 기존 `search-compare` 폴더의 `index.html`을 여세요.
- 예제는 공개 저장소라 내려받는 데 GitHub 로그인은 필요 없습니다. Git을 쓰지 않고 먼저 보려면 **Code → Download ZIP** 후 `index.html`을 여세요.

## 실행 확인

화면에서 **한글·특수문자 예제**를 눌러 네이버·Google·Bing·DuckDuckGo 링크 네 개가 표시되는지 확인합니다. 엔진을 누르면 해당 결과가 새 탭으로 열립니다. 그다음 [채팅으로 Git을 실습하는 지시문](PRACTICE.md)을 사용하세요.

단일 HTML로 동작하므로 Rust, Node.js, API 키, 별도 서버 설치는 필요 없습니다. 검색 결과를 수집하거나 합치지 않으며 검색 기록을 저장하지 않습니다. 검색어는 선택한 검색엔진으로 전달됩니다.
