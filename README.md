🍽️ 오늘 저녁 뭐 먹지?
🎡 저녁 메뉴 룰렛 웹 애플리케이션
오늘 저녁 메뉴를 고민하는 사용자를 위한 랜덤 메뉴 추천 웹사이트입니다.

룰렛을 돌리면 6가지 음식 중 하나가 선택되며, 당첨된 음식의 광주광역시 맛집을 네이버 지도에서 검색할 수 있습니다.

🌐 웹사이트 바로가기
👉 https://sol391.github.io/dinner-roulette/

📌 프로젝트 소개
프로젝트명: 오늘 저녁 메뉴 룰렛
개발 목적: 저녁 메뉴 선택의 어려움 해결
개발 방식: GitHub Copilot 기반 바이브코딩
개발 언어: HTML, CSS, JavaScript
배포 플랫폼: GitHub Pages
지도 서비스: 네이버 지도
🍕 저녁 메뉴
룰렛에는 다음 6가지 메뉴가 포함되어 있습니다.

번호	메뉴
1	🍕 피자
2	🍗 치킨
3	🌶️ 마라탕
4	🥟 탕수육
5	🍔 햄버거
6	🥪 샌드위치
✨ 주요 기능
1. 랜덤 메뉴 추천
룰렛 돌리기 버튼 클릭
6가지 메뉴 중 하나를 무작위 선택
회전 애니메이션 실행
회전 완료 후 당첨 메뉴 표시
2. 파스텔톤 룰렛 디자인
부드러운 파스텔 색상 적용
SVG 기반 원형 룰렛
각 칸 중앙에 메뉴명 배치
모바일 화면 지원
3. 광주광역시 맛집 검색
룰렛 회전이 완료되면 '광주 맛집 찾기' 버튼이 나타납니다.

버튼을 클릭하면 당첨 메뉴에 해당하는 네이버 지도 검색 페이지로 이동합니다.

예시:

치킨 당첨

→ 광주 치킨 맛집 찾기

→ 네이버 지도에서 '광주광역시 치킨 맛집' 검색

4. 지도 버튼 자동 표시
상태	지도 버튼
최초 접속	숨김
룰렛 회전 중	숨김
룰렛 회전 완료	표시
다시 룰렛 돌리기	숨김
🎨 디자인 색상
구분	색상 코드
배경색	#FCF9EC
파스텔 살구	#FBEBDA
파스텔 핑크	#F8BED7
파스텔 라벤더	#C9B5E0
파스텔 연보라	#D7D0F5
파스텔 블루	#B8E3E9
파스텔 연두	#D9F0C7
텍스트	#4A4A6A
🛠️ 사용 기술
기술	사용 목적
HTML5	웹페이지 구조
CSS3	디자인 및 애니메이션
JavaScript	랜덤 메뉴 선택 및 이벤트 처리
SVG	원형 룰렛 구현
GitHub	소스코드 관리
GitHub Pages	웹사이트 배포
네이버 지도	지역 맛집 검색
📂 프로젝트 구조
dinner-roulette/
│
├── index.html
└── README.md
index.html
룰렛 웹 애플리케이션의 전체 코드입니다.

HTML, CSS, JavaScript가 하나의 파일에 포함되어 있습니다.

README.md
프로젝트 소개와 주요 기능, 실행 및 배포 방법을 설명하는 문서입니다.

🚀 실행 방법
1. 프로젝트 다운로드
GitHub 저장소에 접속합니다.

https://github.com/sol391/dinner-roulette

2. HTML 파일 실행
index.html 파일을 다운로드합니다.

다운로드한 파일을 웹브라우저에서 열면 룰렛을 실행할 수 있습니다.

☁️ GitHub Pages 배포 방법
GitHub 저장소 생성
index.html 업로드
Settings 메뉴 클릭
Pages 메뉴 선택
Source에서 Deploy from a branch 선택
Branch를 main으로 설정
Folder를 /(root)로 설정
Save 클릭
배포 완료 후 사이트 접속
배포 주소:

https://sol391.github.io/dinner-roulette/

🔄 자동 배포
GitHub Pages를 사용하여 소스코드 변경 사항을 웹사이트에 반영합니다.

GitHub에서 index.html 수정
Commit changes 클릭
GitHub Pages 배포 실행
배포 완료 후 웹사이트에 변경 사항 반영
🗺️ 네이버 지도 연동
네이버 지도 검색 URL을 사용합니다.

const searchQuery = `광주광역시 ${menu} 맛집`;

const mapURL =
    "https://map.naver.com/p/search/" +
    encodeURIComponent(searchQuery);
당첨 메뉴에 따라 검색어가 자동으로 변경됩니다.

별도의 네이버 지도 API 키 없이 검색 페이지로 연결하는 방식입니다.

📱 모바일 지원
반응형 CSS를 적용하여 PC와 모바일에서 사용할 수 있도록 구성했습니다.

🔮 향후 개선 계획
사용자가 직접 메뉴 추가 및 삭제
지역 선택 기능
음식 종류별 검색 필터
룰렛 효과음 추가
최근 당첨 메뉴 기록
사용자 위치 기반 음식점 검색
📄 프로젝트 요약
본 프로젝트는 GitHub Copilot 기반 바이브코딩을 활용한 웹 애플리케이션 개발 예시입니다.

HTML, CSS, JavaScript로 저녁 메뉴 룰렛을 구현하고, 네이버 지도 검색 기능을 연결했습니다.

GitHub Pages를 활용하여 웹사이트를 배포하고, GitHub를 통한 코드 수정 및 자동 배포 과정을 학습할 수 있도록 구성했습니다.
