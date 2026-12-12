# DK SkyLink

**MSFS 2020 / 2024 · X-Plane 12(시험판) 멀티플레이 프로그램** — 서로의 비행기를 내 심에 띄우고(기종·리버리 매칭), 같은 주파수끼리 텍스트·VHF 음성으로 교신해요.
Fly with Deekay 커뮤니티에서 만들었어요.

![DK SkyLink 화면](docs/images/screenshot.png)

## 다운로드

현재 Fly with Deekay 회원에게만 따로 배포하고 있어요. 설치 파일은 카페 공지를 확인해 주세요.

저장소 접근 권한이 있는 분은 [`release/`](release/) 폴더에서 받을 수 있어요 (최신 2.4.9, 파일 설명은 [release/README.md](release/README.md), 지난 변경은 [CHANGELOG.md](CHANGELOG.md)).

| 파일 | 내용 |
|---|---|
| `DKSkyLink_Setup_2.4.9.zip` | 음성판 설치 파일 |
| `DKSkyLinkLite_Setup_2.4.9.zip` | Lite (음성 없음) 설치 파일 |
| `DKSkyLink_2.4.9_Portable.zip` / `DKSkyLinkLite_2.4.9_Portable.zip` | 설치 없이 쓰는 버전 |
| `DKSkyLink_XPlane12_Plugin_2.4.9.zip` | X-Plane 12 플러그인만 따로 |

## 2.4.9 바뀐 점

- **실시간 지도** — 레이더 화면 왼쪽 위 **실시간 지도 보기** 버튼으로 접속자 위치·항로를 웹 지도로 (누구나 볼 수 있어요)
- **창을 닫으면 시스템 트레이로** — 무전·기체 표시는 계속, 트레이 아이콘 더블클릭으로 열기, 오른쪽 클릭 → 종료 (설정 > 일반에서 끄기 가능)
- **설치 파일이 예전 버전을 자동으로 지우고 새로 설치** — 실행 중이면 끄고 진행, 설정과 SimConnect.dll은 그대로

## 2.4.8 바뀐 점

- **X-Plane ↔ MSFS 자세 수정** — 서로 상대가 기수를 땅에 박고 이륙하던 문제(피치·뱅크 부호가 두 심에서 반대) 해결. **X-Plane·MSFS 유저 모두 2.4.9로** 바꿔 주세요.
- **비행 중 버벅임 개선** — 위치 간격이 들쭉날쭉해도 일정한 속도로 부드럽게 이어요
- **지상 기체가 떠 보이던 문제** — 상대 기체 자신의 지면·무게중심 높이로 맞춤, 푸시백 중 높이 튐 수정
- **`⋯` 메뉴 통일** — 음성판·Lite, MSFS·X-Plane 모두 같은 메뉴, 심에 맞게 내용만 바뀜 (모델 매칭: VMR ↔ CSL, PTT 키 설정 바로가기)
- **트래픽 목록에 심 배지**(MSFS 2024 / 2020 / X-Plane 12)

## 2.4.6 바뀐 점

- **Fly with Deekay 유튜브 채널 카드** — 오른쪽 아래 카드를 누르면 채널, **구독** 버튼을 누르면 구독 확인 창으로 열려요 (`⋯` 메뉴에도 바로가기)
- **PTT를 놓을 때 "칙"** — 무전기 스켈치처럼 짧은 소리 (설정 > 오디오에서 끄기 가능, 음성판)
- **혼신 알림** — 내가 송신하는 중에 같은 주파수에서 다른 사람도 송신하면 혼신음 + "혼신: ○○도 동시에 송신 중" 안내 (음성판)
- **문제 보고용 로그 모으기** — `⋯` 메뉴 → 바탕화면에 zip 하나 (앱 로그, 설정(서버 비밀번호 지움), X-Plane 플러그인 로그, X-Plane Log.txt 관련 줄)
- X-Plane 플러그인 로그 파일 추가 (`plugins\DKSkyLink\Logs\DKSkyLink_XP.log`), 앱·플러그인 모두 1분마다 상태 기록

## 2.4.5 바뀐 점

- **음성판이 실행 직후 꺼지던 문제 해결** — 원인: PTT용 조이스틱 조회(Windows `joyGetPosEx`) 호출 중 프로그램이 죽음. 진단판으로 범인 호출을 찾아 제거했고, 조이스틱 버튼은 Raw Input으로 그대로 받아요. 디케이 PC(조이스틱 11대)에서 정상 실행 확인.
- **Fly with Deekay 서버 전용** — 연결 창은 콜사인·기종·이름·서버 비밀번호만 있어요. 서버 주소는 넣을 필요가 없어요.
- **상태 표시등** — 심·서버·모델을 초록(정상)/노랑(진행 중)/빨강(안 됨) 불로 표시
- 비정상 종료되면 다음 실행은 음성·PTT를 끈 **안전 모드**로 켜져요. 접속 실패 이유도 로그에 남겨요.

## 2.4.1 바뀐 점

- **시작하자마자 꺼지는 문제 일부 수정** — PTT용 조이스틱 이름을 읽을 때 버퍼 크기가 맞지 않아 메모리가 깨지던 버그(Windows 오류 0xC0000374). 조이스틱 이름도 이제 한 글자가 아니라 제대로 보여요. (음성판만 해당, Lite는 영향 없음)
- 기본 서버를 Fly with Deekay 서버로 변경, 예전 주소 설정은 자동으로 옮겨요

## 2.4.0 바뀐 점

- **X-Plane 12 지원 (시험판)** — XPMP2 기반 플러그인. MSFS 사용자와 같은 서버에서 서로 보여요 → [X-Plane 12 설치](docs/XPLANE.md)
- **VRAM 절약** — 기본 최대 20대, 가까운 8대만 항공사 리버리, AI용 가벼운 모델(FSLTL·AIG) 우선 (설정 > 일반)
- **택싱 부드럽게** — 심 프레임마다 위치 갱신, 지면 높이 자주 읽기, 보간 개선
- 기종 코드 별칭 (MD1F→MD11, A35X→A35K 등), "SimConnect.dll 없음" 상태 표시

## 3분 시작하기

1. **설치** — 설치판을 실행해요. 관리자 권한이 필요 없어요. → [설치 방법](docs/INSTALL.md)
2. **MSFS 실행** — DK SkyLink를 켜 두면 MSFS를 감지해서 자동으로 연결돼요. (2020/2024 자동 구분)
3. **연결** — 오른쪽 위 **연결** → 콜사인(예: `KAL017`)과 기종(ICAO, 예: `B738`) 입력 → **연결**
   서버는 Fly with Deekay 서버로 자동 접속해요. **서버 비밀번호**는 카페 공지를 확인해 주세요.
4. 끝. 레이더와 트래픽 목록에 접속한 사람들이 보이고, 내 심에도 상대 기체가 나타나요.

자세한 사용법은 [실행·사용 방법](docs/USAGE.md)에 있어요.

## 문서

| 문서 | 내용 |
|---|---|
| [설치 방법](docs/INSTALL.md) | 설치판/포터블, SimConnect.dll, 기체 모델 팩(FSLTL·AIG), SmartScreen 경고 |
| [실행·사용 방법](docs/USAGE.md) | 연결, 화면 설명, 레이더, 텍스트 교신, 음성 무전·PTT, 모델 매칭(VMR) |
| [변경 기록](CHANGELOG.md) | 버전별 바뀐 점 |
| [X-Plane 12 설치](docs/XPLANE.md) | 플러그인 설치, CSL 모델(Bluebell), 접속 확인, 문제 해결 |
| [문제 해결](docs/TROUBLESHOOTING.md) | 접속 실패, 기체가 안 보임, 소리 문제, PTT 인식 |

## 요구 사항

- Windows 10 / 11 (64비트) — 기본 탑재된 .NET Framework 4.8로 동작, 따로 설치할 런타임 없음
- Microsoft Flight Simulator 2020 / 2024, 또는 X-Plane 12 (+ CSL 모델)
- (MSFS) SimConnect.dll — vPilot 또는 MSFS SDK가 있으면 자동으로 찾아요 ([설치 방법](docs/INSTALL.md#2-simconnectdll))

## 알아 둘 점

- vPilot·VATSIM과 **관계없는 독립 프로그램**이에요. VATSIM 네트워크에는 접속하지 않아요.
- vPilot이 설치돼 있으면 그 설정(콜사인, 규칙 파일, 실패 모델 목록 등)과 설치 기체 스캔 결과를 **읽기만** 해요. VATSIM 로그인 정보는 읽지 않아요.
- 심 자체 멀티플레이어는 꺼 주세요. 같은 사람이 두 번 보일 수 있어요.
- 서명되지 않은 프로그램이라 Windows SmartScreen 경고가 뜰 수 있어요 → **추가 정보 → 실행**.

## 소스에서 빌드

Linux에서 mono 참조 어셈블리(`mono-devel`)와 .NET SDK의 Roslyn으로 .NET Framework 4.8 대상 빌드를 해요.

```bash
./build.sh                                   # out/DKSkyLink.exe, out/DKSkyLinkLite.exe
cd installer && makensis setup.nsi           # 음성판 설치 파일
cd installer && makensis -DLITE setup.nsi    # Lite 설치 파일
```

X-Plane 플러그인은 `xplane/build.sh` 로 교차 빌드해요 (zig c++, [XPMP2](https://github.com/TwinFan/XPMP2) v3.8.0 소스와 X-Plane SDK 4.4.0 필요, `XPMP2=` `SDK=` 로 경로 지정).

음성판은 `VOICE` 기호를 켜고, Lite는 음성·PTT 소스(`Audio/WinMM.cs`, `Audio/VoiceEngine.cs`, `Input/PttInput.cs`)를 빼고 빌드해요.

## 라이선스

[GPL-3.0](LICENSE) — 수정·재배포할 수 있지만, 수정한 프로그램을 배포할 때는 소스도 같은 라이선스로 공개해야 해요.
X-Plane 플러그인은 XPMP2(MIT, `xplane/third_party/XPMP2-LICENSE.txt`)를 포함해요.
