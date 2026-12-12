DK SkyLink 2.3 — MSFS 2020 / 2024 멀티플레이 · 기종/리버리 매칭 · VHF 무전 · 텍스트 교신
Fly with Deekay

■ 구성 (vPilot과 비교)
  vPilot.exe (.NET 4.7.2 WinForms)        → DKSkyLink.exe (.NET 4.8 WinForms, 별도 런타임 설치 불필요)
  SimConnect 관리 래퍼 DLL                 → SimConnect.dll 직접 호출 (추가 DLL 없음)
  ModelScanResult-*.xml 스캔 캐시          → 그대로 읽음 / 없으면 직접 스캔 (aircraft.cfg, livery.cfg)
  .vmr 규칙 파일, ErroneousModels           → 그대로 사용 / 생성 실패 모델을 기억해서 다음부터 건너뜀
  GeoVR (VATSIM 음성)                      → 자체 VHF 음성 (같은 COM 주파수끼리, 거리에 따라 잡음)
  SharpDX DirectInput (PTT)                → Raw Input (조이스틱 버튼 수 제한 없음, 심이 앞에 있어도 동작)
  Plugins 폴더 (IPlugin / IBroker)         → Plugins 폴더 (DKSkyLink.Plugins.IPlugin / IBroker)
  Sounds 폴더                              → 알림음 내장
  logYYYYMMDD.txt                          → %LOCALAPPDATA%\DKSkyLink\logYYYYMMDD.txt
  VATSIM 서버                              → Fly with Deekay 서버. VATSIM 접속은 VATSIM 인증 클라이언트만 가능해서 지원하지 않음

■ 버전
  DK SkyLink   : 멀티 + 모델 매칭 + 텍스트 교신 + VHF 음성 무전 (Lite 판은 2.5.0부터 없음)
  DKSkyLink32.exe 는 64비트 SimConnect.dll 이 없고 vPilot 의 32비트 DLL만 있을 때 앱이 자동으로 바꿔서 켜는 32비트판이에요.

■ 접속 (Fly with Deekay 서버)
  Fly with Deekay 서버로 자동 접속해요 (주소 입력 없음).
  친구들은 콜사인·기종만 넣고 '연결'을 누르면 돼요.

■ 처음 실행
  1. vPilot이 깔려 있으면 콜사인·기종, PTT, 오디오 장치, 표시 거리, 규칙 파일(.vmr), 실패 모델 목록을 자동으로 가져와요.
     (VATSIM 로그인 ID/비밀번호는 읽지 않아요)
  2. MSFS를 켜면 자동으로 연결돼요 (2020/2024 자동 구분).
  3. 설치된 기체 목록은 vPilot 스캔 결과(ModelScanResult-*.xml)가 있으면 그걸 쓰고, 없으면 직접 스캔해요.
  4. '연결' → 콜사인, 기종(ICAO) 입력.

■ SimConnect.dll (MSFS 연결에 필요, 마이크로소프트 SDK 파일이라 같이 배포하지 않음)
  앱이 알아서 찾아요:
   - 프로그램 폴더, MSFS 2024 SDK / MSFS SDK(2020) 의 SimConnect SDK\lib\SimConnect.dll
   - 없으면 PC 안(Program Files, AppData, SDK 폴더 등)을 한 번 찾아서 64비트 DLL을 복사해 둬요.
   - 64비트는 없고 vPilot 의 DLL(32비트)만 있으면 32비트판(DKSkyLink32.exe)으로 자동으로 다시 켜요 (2024 리버리 지정만 안 됨).
  아무것도 없으면: MSFS 설정 → 일반 → 개발자 모드 켜기 → 위쪽 개발자 메뉴 Help → SDK Installer 로 SDK 설치 후 다시 실행.
  2024 리버리 지정 기능은 2024 SDK의 64비트 SimConnect.dll에만 있어요.

■ 서버
  Fly with Deekay 서버 한 곳에서 멀티가 돼요. 주소를 넣을 필요가 없어요.

■ MSFS 설정
  - 심 자체 멀티플레이어는 꺼 주세요 (같은 사람이 두 번 보일 수 있어요).
  - AI 교통량을 줄이면 상대 기체가 더 잘 보여요.

■ 무전
  - 설정 > PTT에서 'PTT 지정'을 누르고 키보드 키, 마우스 옆버튼, 조이스틱 버튼 중 하나를 눌러요.
  - 같은 탭의 '입력 확인'에 지금 누른 키/버튼 이름이 떠요. 안 뜨면 그 입력은 인식이 안 되는 거예요.
    (조이스틱은 Windows 게임 컨트롤러 방식과 Raw Input 두 가지로 같이 읽어요)
  - MSFS를 관리자 권한으로 실행하면 키보드 PTT가 안 잡힐 수 있어요. 그때는 DK SkyLink도 관리자 권한으로 실행하거나 조이스틱 버튼을 쓰세요.
  - 조종석 COM 주파수를 상대와 같게 맞추고 PTT를 누른 채 말해요. COM1/COM2 중 송신(TX) 선택된 쪽으로 나가요.
  - 무전기 전원이 없으면 송수신이 안 되고, 조종석 COM 볼륨 노브와 수신 스위치를 따라가요.
  - 송신 중엔 수신이 안 되고(반이중), 둘이 동시에 송신하면 혼신음이 나요. 거리가 멀면 잡음 속으로 사라져요.

■ 엔진 소리
  상대가 엔진을 끄면 내 심의 상대 기체 엔진도 꺼요 (AI 기체는 엔진이 켜진 채 생기는 경우가 많아서).
  모델에 따라 엔진 끄기 명령이 안 먹는 경우도 있어요.

■ 텍스트 교신 (메시지 창 아래 입력)
  그냥 입력          → 송신 COM 주파수로 텍스트 무전 (같은 주파수에 맞춘 사람만 보임)
  .msg 콜사인 내용   → 개인 메시지 (목록에서 콜사인 더블클릭해도 됨)
  .com1 122.8        → 조종석 COM1 주파수 설정 (.com2 도 가능)
  .x 7000            → 트랜스폰더 설정

■ VMR 규칙 파일 지정
  메인 창 'VMR 규칙' 버튼 (또는 설정 > 모델 매칭 > VMR 파일 지정)
   - 심(MSFS 2024 / 2020)별로 따로 지정. 위에 있는 파일이 먼저 적용돼요 (위로/아래로 버튼).
   - '자동 찾기': Community 폴더의 패키지(FSLTL, AIG 등)와 vPilot 설정에서 .vmr 파일을 찾아 추가.
   - 파일마다 규칙 수와 상태(정상 / 파일 없음 / 읽기 오류)를 보여줘요.
   - .vmr 파일을 메인 창에 끌어다 놓아도 지금 연결된 심의 규칙에 추가돼요.

■ MSFS 2024에서 상대 리버리까지 똑같이 보기
  상대와 같은 기체가 내 심에 있으면 상대 리버리 이름까지 지정해서 띄워요. 이 기능은 MSFS 2024 SDK의 SimConnect.dll에만 있어요.
  vPilot 폴더의 SimConnect.dll은 예전(FSX) 버전이라 이 기능이 없어요 → 2024 SDK가 설치돼 있으면 자동으로 그쪽 DLL을 먼저 써요.
  상단 상태줄에 'MSFS 2024 연결됨 · 리버리 지정 가능/불가'로 표시돼요.
  상대 리버리가 내 심에 없어서 생성이 실패하면, 그 모델을 실패 목록에 넣지 않고 기본 리버리로 다시 띄워요.

■ 모델 매칭 순서
  1) 상대와 같은 기체(타이틀)가 내 심에 있으면 그대로 (2024는 리버리까지)
  2) 규칙(.vmr): 항공사+기종 → 설치 모델: 항공사+기종 → 규칙: 기종 → 설치 모델: 기종
  3) 같은 계열 대체 기종 (예: A20N → A320 → A21N …, B77W → B773 …)
  4) 기본 모델 → 내 기체
  생성에 실패한 모델은 실패 목록에 기억하고 바로 다음 후보로 넘어가요 (설정 > 모델 매칭에서 비우기 가능).

■ 플러그인
  Plugins 폴더에 DLL을 넣으면 시작할 때 읽어요. DKSkyLink.exe를 참조하고 DKSkyLink.Plugins.IPlugin을 구현하면 돼요.
  IBroker로 텍스트 무전 송수신, 개인 메시지, 접속/기체 추가·삭제, 송신 상태 이벤트, PTT 제어를 쓸 수 있어요.

■ 문제 해결
  안 될 때는 오른쪽 위 "설정" 메뉴 → '문제 보고용 로그 모으기' → 바탕화면에 생긴 zip 파일을 디케이에게 보내 주세요.
  (앱 로그, 설정(서버 비밀번호는 지움), X-Plane 플러그인 로그, X-Plane Log.txt 관련 줄이 들어가요)
  실행하자마자 꺼짐               → 다시 실행하면 '안전 모드'(음성·PTT 끔)로 켜져요. 멀티는 그대로 돼요. 로그 폴더의 log 파일을 디케이에게 보내 주세요
  "SimConnect.dll 없음"           → 위 SimConnect.dll 항목
  "서버가 연결을 거부했어요"       → Fly with Deekay 서버 점검 중인지 카페 공지 확인
  "응답이 없어요"                  → 내 인터넷 연결, 회사·학교 망 차단 여부
  상대 기체가 안 보임              → 표시 거리(기본 40nm), 목록의 '표시 모델' 칸, 로그 폴더의 log 파일
  송신 불가: 무전기 전원이 없어요  → 배터리/에비오닉스 스위치
  상대 말이 안 들림                → 내 COM 주파수, 수신 스위치, 조종석 COM 볼륨, 거리
  설정·로그 폴더: %LOCALAPPDATA%\DKSkyLink

■ X-Plane 12 (2.4 새 기능, 시험판)
  1) 오른쪽 위 "설정" 메뉴 → "X-Plane 12 플러그인 설치…" (또는 XPlanePlugin\DKSkyLink 폴더를 X-Plane 12\Resources\plugins 에 복사)
  2) CSL 모델(Bluebell 등)을 X-Plane 12\Resources\plugins\DKSkyLink\Resources\CSL 에 넣기
     (xPilot 을 쓰고 있으면 xPilot 의 CSL 폴더를 자동으로 같이 써요)
  3) DK SkyLink 앱을 켠 상태에서 X-Plane 실행 → 상단에 "● X-Plane 12" 표시
  MSFS 사용자와 X-Plane 사용자가 같은 서버에서 서로 보여요. 상대 기체는 기종(ICAO)·항공사 코드로 CSL 모델을 골라요.
  X-Plane 쪽 기록: X-Plane 12\Log.txt 의 "DK SkyLink" 줄.

■ VRAM 경고 / 택싱 끊김 (2.4)
  설정 > 일반:  최대 표시 기체 수(기본 20), 항공사 리버리 대수(가까운 8대, 나머지는 기종 기본 리버리)
  기본은 AI용 가벼운 모델(FSLTL·AIG)만 써요. "일반(풀) 기체도 쓰기"를 켜면 VRAM 을 많이 써요.
  위치는 심이 화면을 그릴 때마다 갱신하고, 지면 높이도 자주 읽어서 택싱이 부드러워졌어요.
