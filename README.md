# DK SkyLink

**MSFS 2020 / 2024 멀티플레이 프로그램** — 서로의 비행기를 내 심에 띄우고(기종·리버리 매칭), 같은 주파수끼리 텍스트·VHF 음성으로 교신해요.
Fly with Deekay 커뮤니티에서 만들었어요.

![DK SkyLink 화면](docs/images/screenshot.png)

## 다운로드

| 버전 | 기능 | 설치판 | 포터블(압축만 풀기) |
|---|---|---|---|
| **DK SkyLink** | 멀티 + 모델 매칭 + 텍스트 교신 + **VHF 음성 무전** | [DKSkyLink_Setup_2.3.0.exe](https://github.com/flydeekay/DKSkyLink/raw/main/release/DKSkyLink_Setup_2.3.0.exe) | [DKSkyLink_2.3.0_Portable.zip](https://github.com/flydeekay/DKSkyLink/raw/main/release/DKSkyLink_2.3.0_Portable.zip) |
| **DK SkyLink Lite** | 멀티 + 모델 매칭 + 텍스트 교신 (음성 없음, 더 가벼움) | [DKSkyLinkLite_Setup_2.3.0.exe](https://github.com/flydeekay/DKSkyLink/raw/main/release/DKSkyLinkLite_Setup_2.3.0.exe) | [DKSkyLinkLite_2.3.0_Portable.zip](https://github.com/flydeekay/DKSkyLink/raw/main/release/DKSkyLinkLite_2.3.0_Portable.zip) |

링크를 누르면 바로 다운로드돼요. 브라우저가 "일반적으로 다운로드되지 않는 파일" 경고를 띄우면 **…(더보기) → 유지**를 눌러요.
두 버전은 같은 서버에 같이 접속돼요. Lite 사용자는 음성만 못 들을 뿐, 서로 보이는 것과 텍스트 교신은 똑같아요.

## 3분 시작하기

1. **설치** — 설치판을 실행해요. 관리자 권한이 필요 없어요. → [설치 방법](docs/INSTALL.md)
2. **MSFS 실행** — DK SkyLink를 켜 두면 MSFS를 감지해서 자동으로 연결돼요. (2020/2024 자동 구분)
3. **연결** — 오른쪽 위 **연결** → 콜사인(예: `KAL017`)과 기종(ICAO, 예: `B738`) 입력 → **연결**
   서버 주소 `flydeekay.iptime.org`(포트 47810)는 기본으로 들어 있어요.
4. 끝. 레이더와 트래픽 목록에 접속한 사람들이 보이고, 내 심에도 상대 기체가 나타나요.

자세한 사용법은 [실행·사용 방법](docs/USAGE.md)에 있어요.

## 문서

| 문서 | 내용 |
|---|---|
| [설치 방법](docs/INSTALL.md) | 설치판/포터블, SimConnect.dll, 기체 모델 팩(FSLTL·AIG), SmartScreen 경고 |
| [실행·사용 방법](docs/USAGE.md) | 연결, 화면 설명, 레이더, 텍스트 교신, 음성 무전·PTT, 모델 매칭(VMR) |
| [서버 열기](docs/SERVER.md) | 내 PC를 서버로 쓰기, 포트포워딩, 방화벽, DDNS, 전용 서버 실행 |
| [문제 해결](docs/TROUBLESHOOTING.md) | 접속 실패, 기체가 안 보임, 소리 문제, PTT 인식 |

## 요구 사항

- Windows 10 / 11 (64비트) — 기본 탑재된 .NET Framework 4.8로 동작, 따로 설치할 런타임 없음
- Microsoft Flight Simulator 2020 또는 2024
- SimConnect.dll — vPilot 또는 MSFS SDK가 있으면 자동으로 찾아요 ([설치 방법](docs/INSTALL.md#2-simconnectdll))

## 알아 둘 점

- vPilot·VATSIM과 **관계없는 독립 프로그램**이에요. VATSIM 네트워크에는 접속하지 않아요.
- vPilot이 설치돼 있으면 그 설정(콜사인, 규칙 파일, 실패 모델 목록 등)과 설치 기체 스캔 결과를 **읽기만** 해요. VATSIM 로그인 정보는 읽지 않아요.
- 심 자체 멀티플레이어는 꺼 주세요. 같은 사람이 두 번 보일 수 있어요.
- 서명되지 않은 프로그램이라 Windows SmartScreen 경고가 뜰 수 있어요 → **추가 정보 → 실행**.

## 소스에서 빌드

Linux에서 mono 참조 어셈블리(`mono-devel`)와 .NET SDK의 Roslyn으로 .NET Framework 4.8 대상 빌드를 해요.

```bash
./build.sh                                   # out/DKSkyLink.exe, out/DKSkyLinkLite.exe, out/DKSkyLinkServer.exe
cd installer && makensis setup.nsi           # 음성판 설치 파일
cd installer && makensis -DLITE setup.nsi    # Lite 설치 파일
```

음성판은 `VOICE` 기호를 켜고, Lite는 음성·PTT 소스(`Audio/WinMM.cs`, `Audio/VoiceEngine.cs`, `Input/PttInput.cs`)를 빼고 빌드해요.

## 라이선스

[GPL-3.0](LICENSE) — 수정·재배포할 수 있지만, 수정한 프로그램을 배포할 때는 소스도 같은 라이선스로 공개해야 해요.
