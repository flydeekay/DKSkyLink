# X-Plane 12 설치 (시험판)

X-Plane 12 유저는 **앱 + 플러그인 + CSL 모델** 세 가지가 필요해요. 처음 한 번만 하면 돼요.
X-Plane 유저는 SimConnect.dll 이 필요 없어요 (앱 상단의 "SimConnect.dll 없음" 표시는 무시).

## 준비물

| 항목 | 받는 곳 |
|---|---|
| X-Plane 12 (최신 업데이트 권장) | Steam 또는 X-Plane 공식 설치 프로그램 |
| DK SkyLink 2.4.8 이상 (상대 MSFS 유저도 2.4.8 이상) | Fly with Deekay 카페 공지 |
| CSL 모델 (추천: Bluebell) | [X-Plane.org — Bluebell OBJ8 CSL packages](https://forums.x-plane.org/index.php?/files/file/37041-bluebell-obj8-csl-packages/) (제작자 [GitHub](https://github.com/oktal3700/bluebell)이 안내하는 공식 다운로드 위치) |

## 1. 플러그인 설치

**방법 A (추천)** — X-Plane 을 끈 상태에서 DK SkyLink 앱 오른쪽 위 **설정** 메뉴 → **X-Plane 12 플러그인 설치…** → X-Plane 12 폴더 확인/선택

**방법 B** — `DKSkyLink_XPlane12_Plugin_2.5.0.zip` 을 풀어 `DKSkyLink` 폴더를 통째로 `X-Plane 12\Resources\plugins\` 에 넣기

```
X-Plane 12\Resources\plugins\DKSkyLink\
├─ win_x64\DKSkyLink.xpl
└─ Resources\
   ├─ CSL\          ← CSL 모델을 넣는 곳
   ├─ Doc8643.txt
   └─ related.txt …
```

## 2. CSL 모델 넣기

CSL 이 없으면 상대 기체가 보이지 않아요. **xPilot 을 쓰고 있다면 건너뛰세요** — `plugins\xPilot\Resources\CSL` 도 자동으로 같이 읽어요.

1. Bluebell 파일을 모두 받기 (기체 계열별로 나뉘어 있어요)
2. X-Plane 을 끄고 압축 해제
3. 패키지 폴더(`BB_Airbus`, `BB_Boeing` …)를 **폴더째** `DKSkyLink\Resources\CSL\` 에 나란히 넣기
4. 각 패키지 폴더 안에 `xsb_aircraft.txt` 가 있으면 정상 (5단계 깊이까지 찾아요)

## 3. 접속 확인

1. DK SkyLink 앱을 켜고 서버에 **연결**
2. X-Plane 12 실행 → 플러그인이 앱에 자동 연결 (내 PC 안 127.0.0.1:47811)
3. 앱 상단 확인

| 표시 | 뜻 |
|---|---|
| ● X-Plane 12 | 플러그인 연결 정상 |
| ● CSL 1,234 | CSL 모델을 읽음 |
| ○ CSL 없음 | CSL 위치 확인 → 2단계 |
| ○ 심 대기 | 플러그인이 안 붙음 → 아래 문제 해결 |

X-Plane 메뉴 **Plugins → DK SkyLink → Show callsigns** 로 호출부호 표시를 켜고 끌 수 있어요.

## 문제 해결

| 증상 | 확인할 것 |
|---|---|
| 계속 "○ 심 대기" | `plugins\DKSkyLink\win_x64\DKSkyLink.xpl` 위치, X-Plane Plugins 메뉴에 DK SkyLink 가 있는지 |
| "○ CSL 없음" | 패키지 폴더 안 `xsb_aircraft.txt`, `DKSkyLink\Resources\CSL` 아래인지 |
| 일부 기종만 보임 | Bluebell 파일을 전부 받았는지 |
| 다른 기종으로 보임 | 그 기종 CSL 이 없어서 비슷한 기종으로 대신 그림 |
| 설치 중 "덮어쓰지 못했어요" | X-Plane 을 끄고 다시 |
| "포트 47811 을 열지 못했어요" | DK SkyLink 가 두 개 켜져 있는지 |

안 되면 DK SkyLink 오른쪽 위 **설정** 메뉴 → **문제 보고용 로그 모으기** → 바탕화면의 zip 파일을 카페에 올려 주세요.
zip 에는 플러그인 로그(`plugins\DKSkyLink\Logs\DKSkyLink_XP.log`), X-Plane `Log.txt` 의 관련 줄, CSL 설치 상태가 함께 들어가요.

## 알려진 한계 (시험판)

- 실제 X-Plane 12 에서의 동작은 아직 테스트 중이에요 (빌드·앱 쪽 연결 테스트는 통과).
- 무전 주파수·송수신 선택·트랜스폰더 값 읽기는 실제 기체로 확인이 필요해요.
- 상대 리버리는 항공사 코드(호출부호 앞 3글자)+기종으로 고른 CSL 이라 실제와 다를 수 있어요.
- 상대 엔진 소리는 없어요 (소리 기능 없이 빌드).
