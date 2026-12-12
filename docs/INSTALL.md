# 설치 방법

[← 처음으로](../README.md)

## 1. 프로그램 설치

### 설치판 (추천)
1. 카페 공지에서 `DKSkyLink_Setup_x.y.z.exe`(음성판) 또는 `DKSkyLinkLite_Setup_x.y.z.exe`(Lite)를 받아요.
2. 실행하면 **"Windows의 PC 보호"** 창이 뜰 수 있어요 → **추가 정보** → **실행**.
   (코드 서명 인증서가 없는 프로그램이라 뜨는 경고예요.)
3. 설치 위치는 기본값(`%LOCALAPPDATA%\Programs\DK SkyLink`) 그대로 **설치**. 관리자 권한이 필요 없어요.
4. 바탕화면과 시작 메뉴에 바로가기가 생겨요.

설치판이 하는 일:
- 프로그램 파일 복사, 바로가기 생성, 제어판 '프로그램 제거'에 등록
- vPilot이 있으면 `SimConnect.dll`을 프로그램 폴더로 복사
- .NET Framework 4.8이 없으면 안내 (Windows 10 1903 이상/11에는 기본 포함)

### 포터블판
1. `..._Portable.zip`을 원하는 폴더에 압축을 풀어요.
2. `DKSkyLink.exe`(또는 `DKSkyLinkLite.exe`)를 실행해요.

### 제거
제어판 → 프로그램 제거 → **DK SkyLink**. 설정(`%LOCALAPPDATA%\DKSkyLink`)은 남겨 둬서 다시 설치하면 그대로 이어져요.

### 업데이트
새 설치판을 그냥 실행하면 덮어써요. 실행 중이면 먼저 DK SkyLink를 꺼 주세요.

## 2. SimConnect.dll

MSFS와 통신하는 데 필요한 파일이에요. 아래 순서로 **자동으로 찾아요** — 하나만 있으면 돼요.

1. 프로그램 폴더의 `SimConnect.dll`
2. MSFS 2024 SDK: `C:\MSFS 2024 SDK\SimConnect SDK\lib\SimConnect.dll` (또는 환경변수 `MSFS2024_SDK`)
3. MSFS 2020 SDK: `C:\MSFS SDK\SimConnect SDK\lib\SimConnect.dll` (또는 `MSFS_SDK`)
4. vPilot 폴더: `%LOCALAPPDATA%\vPilot\SimConnect.dll`

- **vPilot을 쓰는 사람은 그대로 돼요.**
- vPilot도 SDK도 없으면: MSFS 개발자 모드 → Help → SDK Installer로 SDK를 설치하거나, SDK의 `SimConnect.dll`을 프로그램 폴더에 복사해요.
- MSFS 2024에서 **상대 리버리까지 똑같이** 보려면 MSFS 2024 SDK의 DLL이 필요해요. vPilot의 DLL은 예전 버전이라 이 기능이 없어요. 상단 상태 표시에 "리버리 지정 가능/불가"로 나와요.

## 3. 기체 모델 팩 (상대를 다양하게 보려면)

상대 비행기는 **내 PC에 설치된 모델**로 보여요. AI 기체 모델 팩이 있으면 항공사·기종별로 맞춰서 보여줘요.

- **FSLTL** (무료, 추천) 또는 **AIG** 모델을 설치하고, 함께 제공되는 규칙 파일(`.vmr`)을 지정해요.
- 규칙 파일 지정: 오른쪽 위 `⋯` → **모델 매칭 규칙 (VMR)** → **자동 찾기** (Community 폴더에서 찾아줘요)
- vPilot을 쓰고 있었다면 처음 실행할 때 vPilot의 규칙 파일 설정을 자동으로 가져와요.
- 2.4부터는 VRAM 절약을 위해 **AI용 가벼운 모델(FSLTL·AIG 등)만** 써요. 그래서 모델 팩을 설치하는 걸 강하게 권해요.
- 모델 팩이 없으면 상대가 **기본 모델**(설정 > 모델 매칭의 "기본 모델")로 보여요. 일반(풀) 기체나 내 기체로라도 띄우려면 설정 > 일반 > **"일반(풀) 기체도 쓰기"**를 켜요 (VRAM을 많이 써요).

## 4. 처음 실행할 때

- vPilot이 설치돼 있으면 콜사인·기종, PTT, 오디오 장치, 표시 거리, 규칙 파일, 실패 모델 목록을 가져와요.
- 설치 기체 목록은 vPilot 스캔 결과(`ModelScanResult-*.xml`)가 있으면 그걸 쓰고, 없으면 처음 한 번 직접 스캔해요(조금 걸려요).
- 설정·로그는 `%LOCALAPPDATA%\DKSkyLink`에 저장돼요 (`⋯` → 설정·로그 폴더 열기).

## 5. X-Plane 12 유저

X-Plane 12 는 SimConnect.dll 이 필요 없고, 대신 **플러그인 + CSL 모델**이 필요해요 → [X-Plane 12 설치](XPLANE.md)

다음: [실행·사용 방법](USAGE.md)
