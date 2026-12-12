# 서버 운영 (운영자용)

[← 처음으로](../README.md)

2.4.5부터 DK SkyLink는 **Fly with Deekay 오라클 서버 한 곳에만** 접속해요. 사용자가 서버를 열거나 주소를 넣는 기능은 없어요.

| 항목 | 값 |
|---|---|
| 서버 | Oracle Cloud (Ubuntu), 서비스 이름 `dkskylink` |
| 포트 | TCP 47810 |
| 서버 프로그램 | `/opt/dkskylink/DKSkyLinkServer.dll` (.NET 8) |
| 설정 파일 | `/etc/default/dkskylink` (포트·이름·비밀번호) |

## 운영 도구 (`tools/server/`)

Windows에서 더블클릭으로 쓰는 도구예요. SSH 키는 `%USERPROFILE%\Downloads\DKSkyLinkServer_Linux\oci.key` 를 써요.

| 파일 | 하는 일 |
|---|---|
| `check-server.bat` (+ `check.sh`) | 서버 점검만 (바꾸는 것 없음): 47810을 잡은 프로그램, 서비스 상태·최근 기록, 비밀번호 설정 여부. 비밀번호 값은 `***`로 가려요. 결과: `%LOCALAPPDATA%\DKSkyLink\server-check.txt` |
| `fix-password.bat` (+ `fix-password.ps1`, `fixpw.sh`) | 서버 비밀번호 변경·해제. 저장 전 허용 밖 글자(BOM·줄바꿈 등)를 지우고, 저장된 값의 길이와 이상 글자만 보여 줘요. 결과: `%LOCALAPPDATA%\DKSkyLink\server-fix.txt` |

> 예전 `set-password.bat`은 쓰지 마세요. Windows PowerShell이 붙이는 BOM(`ef bb bf`)이 비밀번호로 저장돼서, 어떤 비밀번호를 넣어도 "틀렸어요"가 나왔어요.

## 직접 접속할 때

```powershell
ssh -i "$env:USERPROFILE\Downloads\DKSkyLinkServer_Linux\oci.key" ubuntu@161.33.3.170
sudo systemctl status dkskylink
sudo journalctl -u dkskylink -n 50
```

## 오라클 콘솔에서 열어 둘 것

- 보안 목록(Security List) Ingress: Source `0.0.0.0/0`, TCP, 포트 `47810`
- 서버 안 iptables에도 47810 허용 (설치 스크립트가 처리)
