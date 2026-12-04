나의 가계부 - iPhone 홈 화면 설치용 PWA

파일:
- index.html: 가계부 앱
- manifest.webmanifest: 홈 화면 앱 설정
- sw.js: 오프라인 캐시
- icon-180.png / icon-192.png / icon-512.png: 앱 아이콘

설치 방법:
1. 아래 파일들을 모두 HTTPS 정적 호스팅에 업로드합니다.
2. 아이폰 Safari에서 배포된 HTTPS 주소를 엽니다.
3. 공유 버튼 > 홈 화면에 추가를 누릅니다.
4. 홈 화면의 '가계부' 아이콘으로 실행합니다.

GitHub Pages를 이용하는 경우:
- GitHub에서 새 Public 저장소를 만듭니다.
- 이 ZIP의 파일들을 저장소 최상위(root)에 업로드합니다.
- Settings > Pages > Deploy from a branch > main / (root) > Save를 선택합니다.
- 배포가 끝나면 표시되는 https://...github.io/... 주소를 Safari에서 엽니다.

데이터 안내:
거래 내역은 브라우저의 localStorage에 저장됩니다. 동일 아이폰/브라우저에서 사용하고,
기기 변경이나 브라우저 데이터 삭제 전에 앱의 데이터 관리 메뉴에서 JSON 백업을 저장하세요.
이 앱은 금융기관 계정과 연결되지 않으며 App Store 앱(.ipa)은 아닙니다.
