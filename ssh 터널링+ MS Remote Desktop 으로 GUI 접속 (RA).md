### 1. Mac 터미널에서 SSH 터널 생성

```
ssh -N -L 13389:127.0.0.1:3389 mcnl@192.168.0.218
```

명령어 실행 후 비밀번호 입력
출력 없는게 정상임

### 2. Mac에서 Remote Desktop 실행

기존에 사용하던 Microsoft Remote Desktop(Windows App)을 열고, 저장된 연결을 실행

| 항목    | 설정                  |
| ----- | ------------------- |
| PC 주소 | `127.0.0.1:13389`   |
| 사용자   | 기존에 설정한 RDP 계정      |
| 연결 방식 | RDP over SSH Tunnel |

예전에 설정해 둔 `.rdp` 파일이 있으면 그것 실행
### 3. 연결이 안 되는 경우

새 터미널에서 일반 SSH로 서버에 접속,

```
ssh mcnl@192.168.0.218
```

이후 RDP 서비스를 확인하고 필요하면 재시작.

```
sudo systemctl restart gnome-remote-desktop.service
sudo ss -ltnp | grep ':3389'
```

`3389` 포트가 `LISTEN` 상태라면 RDP 서비스가 실행 중임
