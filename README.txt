스마트 스쿨 AI 비서 - 설치용 PWA 패키지

구성
- index.html: 앱 본체
- manifest.json: 홈 화면 설치 정보
- icon-192.png / icon-512.png: 앱 아이콘
- service-worker.js: 앱 파일 캐시
- README.txt: 안내

설치 방법
1. 이 폴더의 파일을 모두 HTTPS를 지원하는 정적 웹 호스팅에 업로드합니다.
   예: GitHub Pages, Netlify 등
2. 업로드된 사이트 주소를 Chrome(안드로이드) 또는 Safari(iPhone)로 엽니다.
3. Android: 브라우저 메뉴에서 '앱 설치' 또는 '홈 화면에 추가'를 선택합니다.
   iPhone: Safari 공유 메뉴에서 '홈 화면에 추가'를 선택합니다.

주의 사항
- 이 ZIP만으로 인터넷에 공개된 앱 주소가 자동 생성되는 것은 아닙니다. 먼저 호스팅이 필요합니다.
- 소스의 Gemini API 키(apiKey)는 빈 문자열입니다. 따라서 AI 브리핑의 생성형 AI 기능과 시간표 이미지의 Gemini 분석은 API 키/안전한 서버 설정 없이는 작동하지 않을 수 있습니다.
- Firebase 설정도 외부 환경 변수(__firebase_config 등)가 제공되지 않으면 클라우드 동기화가 아닌 현재 세션 저장 모드로 동작합니다.
- Tailwind, Google Fonts, Lucide, Tesseract.js 및 Firebase 모듈 등 외부 리소스를 사용하므로 일부 기능은 인터넷 연결이 필요합니다.
- 웹 페이지 내부 타이머/알림은 브라우저가 완전히 종료되거나 운영체제가 백그라운드 실행을 제한하면 울리지 않을 수 있습니다. 완전히 종료한 뒤에도 알람이 필요하면 앱 화면에서 안내하는 기기 기본 시계/캘린더 등록을 이용하고, 실제 기기에서 테스트하세요.
- 현재 위치 날씨 기능은 브라우저 위치 권한 및 HTTPS 환경이 필요할 수 있습니다.
