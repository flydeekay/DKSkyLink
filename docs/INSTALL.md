# 설치 방법

[← 처음으로](../README.md)

## 1. 프로그램 설치

### 설치판 (추천)
1. 카페 공지에서 `DKSkyLink_Setup_x.y.z.exe`를 받아요. (Lite 판은 2.5.0부터 없어요)
2. 실행하면 **"Windows의 PC 보호"** 창이 뜰 수 있어요 → **추가 정보** → **실행**.
   (코드 서명 인증서가 없는 프로그램이라 뜨는 경고예요.)
3. 설치 위치는 기본값(`%LOCALAPPDATA%\Programs\DK SkyLink`) 그대로 **설치**. 관리자 권한이 필요 없어요.
4. 바탕화면과 시작 메뉴에 바로가기가 생겨요.

설치판이 하는 일:
- 프로그램 파일 복사, 바로가기 생성, 제어판 '프로그램 제거'에 등록
- 실행 중이면 끄고, 예전 버전을 지운 뒤 설치 (설정은 그대로)
- .NET Framework 4.8이 없으면 안내 (Windows 10 1903 이상/11에는 기본 포함)

### 포터블판
1. `..._Portable.zip`을 원하는 폴더에 압축을 풀어요.
2. `DKSkyLink.exe`를 실행해요. (`DKSkyLink32.exe`는 32비트 SimConnect.dll 만 있을 때 앱이 알아서 써요)

### 제거
제어판 → 프로그램 제거 → **DK SkyLink**. 설정(`%LOCALAPPDATA%\DKSkyLink`)은 남겨 둬서 다시 설치하면 그대로 이어져요.

### 업데이트
새 설치판을 그냥 실행하면 돼요. 실행 중이면 꺼 주고, 예전 버전을 지운 뒤 새로 설치해요.

## 2. SimConnect.dll

MSFS와 통신하는 데 필요한 파일이에요. 마이크로소프트 SDK 파일이라 DK SkyLink 에 같이 넣어 배포하지 않고, **앱이 PC에서 찾아 써요.**

1. 이미 알고 있는 위치: 프로그램 폴더, MSFS 2024 SDK(`C:\MSFS 2024 SDK\SimConnect SDK\lib`, 환경변수 `MSFS2024_SDK`), MSFS 2020 SDK(`C:\MSFS SDK\SimConnect SDK\lib`, `MSFS_SDK`), 전에 찾아 둔 복사본(`%LOCALAPPDATA%\DKSkyLink\SimConnect`)
2. 없으면 **PC 안을 한 번 찾아봐요**: Program Files, AppData, 각 드라이브의 MSFS SDK 폴더 등 (Little Navmap·SPAD.neXt 같은 프로그램이 들고 있는 64비트 DLL도 찾아요). 찾으면 복사해 두고 다음부터 바로 써요.
3. 64비트는 없고 **vPilot 의 DLL(32비트)만 있으면** → **32비트판(DKSkyLink32.exe)으로 자동으로 다시 켜요.** 기능은 같고, MSFS 2024 리버리 지정만 안 돼요. 나중에 SDK를 깔면 다음 실행부터 64비트로 돌아가요.
4. 아무것도 없으면: MSFS 설정 → 일반에서 **개발자 모드**를 켜고, 위쪽 개발자 메뉴 **Help → SDK Installer** 로 SDK를 설치한 뒤 DK SkyLink 를 다시 켜요.

- MSFS 2024에서 **상대 리버리까지 똑같이** 보려면 MSFS 2024 SDK의 64비트 DLL이 필요해요.
- 상단 상태 표시의 "SimConnect.dll 없음"은 MSFS 가 켜져 있을 때만 나와요 (X-Plane 유저에게는 안 나와요).

## 3. 기체 모델 팩 (상대를 다양하게 보려면)

상대 비행기는 **내 PC에 설치된 모델**로 보여요. AI 기체 모델 팩이 있으면 항공사·기종별로 맞춰서 보여줘요.

- **FSLTL** (무료, 추천) 또는 **AIG** 모델을 설치하고, 함께 제공되는 규칙 파일(`.vmr`)을 지정해요.
- 규칙 파일 지정: 오른쪽 위 **설정** → **모델 매칭 규칙 (VMR)** → **자동 찾기** (Community 폴더에서 찾아줘요)
- vPilot을 쓰고 있었다면 처음 실행할 때 vPilot의 규칙 파일 설정을 자동으로 가져와요.
- 2.4부터는 VRAM 절약을 위해 **AI용 가벼운 모델(FSLTL·AIG 등)만** 써요. 그래서 모델 팩을 설치하는 걸 강하게 권해요.
- 모델 팩이 없으면 상대가 **기본 모델**(설정 > 모델 매칭의 "기본 모델")로 보여요. 일반(풀) 기체나 내 기체로라도 띄우려면 설정 > 일반 > **"일반(풀) 기체도 쓰기"**를 켜요 (VRAM을 많이 써요).

## 4. 처음 실행할 때

- vPilot이 설치돼 있으면 콜사인·기종, PTT, 오디오 장치, 표시 거리, 규칙 파일, 실패 모델 목록을 가져와요.
- 설치 기체 목록은 vPilot 스캔 결과(`ModelScanResult-*.xml`)가 있으면 그걸 쓰고, 없으면 처음 한 번 직접 스캔해요(조금 걸려요).
- 설정·로그는 `%LOCALAPPDATA%\DKSkyLink`에 저장돼요 (오른쪽 위 **설정** → 설정·로그 폴더 열기).

## 5. X-Plane 12 유저

X-Plane 12 는 SimConnect.dll 이 필요 없고, 대신 **플러그인 + CSL 모델**이 필요해요 → [X-Plane 12 설치](XPLANE.md)

다음: [실행·사용 방법](USAGE.md)
