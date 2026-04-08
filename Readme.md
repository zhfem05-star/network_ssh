# SSH 집 컴퓨터 접속하기

## STEP A to Z

### 1. 집 PC에 Open SSH 서버 설치

- 집 PC에서 설정 가능 관리자 권한으로 실행한 Powershell을 통해 아래와 같은 명령어 실행
    
    ```powershell
    Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
    ```
    
- 설치 후 서비스 시작 및 자동시작 설정
    
    ```powershell
    Start-Service sshd
    Set-Service -Name sshd -StartupType Automatic
    ```
    

### 2. 집 PC 방화벽 열기

- SSH는 기본적으로 22번 포트를 사용하고 Windonws에선 보통 해당 포트를 막아놓음
    
    ```powershell
    # 관리자 PowerShell에서 실행
    New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
    ```
    

### 3. 집 PC 내부 IP 확인

- CMD 창 열고 ipconfig로 현재 컴퓨터에 연결되어 있는 IP 확인

### 4. 공유기 설정

- 특정 외부 포트 번호(보안 이유로 임의의 숫자 8080이라 하겠음)로 들어오면 22번 포트로 연결되게 설정(포트포워딩)
이렇게 해야 외부 봇들의 브루트포스 공격을 받지 않음
    - 서비스이름(SSH), 프로토콜(TCP), 외부포트(8080), 내부IP(xxx.xxx.xxx.xxx), 내부포트(22), 소스IP(외부에서 접근하는 IP 정하는 곳)
- 이후 DDNS 설정에 들어가서 도메인 주소 정해줘야 함(IP가 동적으로 바뀔 수 있기 때문에 이런 식으로 DNS를 설정해줘야 함)
    - DNS 주소 설정하듯이 하면 됨

### 5. 공개키 개인키 설정

- AWS EC2에서 Pem키 만든 것 처럼 SSH 접속용 키를 따로 만들어야 함
- 두 개 다 클라이언트 컴퓨터에서 생성해야 하고 공개키를 호스트 컴퓨터에, 개인키를 접속할 클라이언트에 두어야 가능
- `ssh-keygen -t {{생성할 키 종류}} -C “태깅용아무이름”`  이렇게 생성 가능함
- 이러면 두 파일이 .ssh 폴더에 생기고 이를 옮겨야 함
    - 옮기는 과정은 호스트 컴퓨터에서 빈 파일을 만든 다음(vscode로 하는 게 편함) 같은 네트워크 내에서 클라이언트 컴퓨터 안에 있는 공개키를 복사, SSH로 연결한 다음(이러면 포트포워딩을 했어도 내부 네트워크라 상관없음) 만든 빈 파일 안에 공개키 내용을 echo로 빈 파일에 붙여넣기
    - 이후 해당 파일에 권한 설정을 해야 함. 하지 않을 경우 보안 상 SSH가 이 키 파일에 접근하지 않음 방법은 아래와 같음
        - 공개키 파일 속성 → 보안 → 고급 → 상속사용안함(선택지 나오면 위에 거 선택) → 사용 권한을 변경하려면~ 옆에 있는 편집 → 터미널에서 실행할 사용자명 외의 모든 그룹, 사용자 이름 지우기*※ 이거 안하면 보안이 낮은 키라는 이유로 접속 안 시켜줌*
    - 이 과정에서 몇 가지 오류가 있었는데 그 중 대표적으로 계정 문제가 있었음. 계정이 관리자 계정이며 SSH 폴더를 다른 곳에 넣어야 하는 문제가 있었음. 이로 인해 .ssh 폴더에 공개키를 넣어도 공개키가 인식이 안 되는 문제가 있었음
    - 그리고 실제 계정 이름과 Users안에 있는 계정 이름이 다른 문제가 있었음. 이는 터미널을 통해 현재 계정의 이름을 조회하면 되고 아래 명령어를 시행하면 현재 계정의 이름을 알 수 있음
        
        ```powershell
        whoami
        ```
        
- 마지막으로 `notepad C:\ProgramData\ssh\sshd_config` 를 관리자 권한으로 실행시킨 다음 아래 두 줄의 주석을 제거하여 접속 시 인증키 확인하고 비밀번호는 안 칠 수 있게 변경
    
    ```powershell
    # 단 무조건 키 접속 테스트 확인 후 설정해야 함
    # 키가 문제없이 연결되어 있으면 비밀번호를 치지 않고 들어 갈 수 있으니 이를 통해 확인
    # 이후 아래 설정으로 변경
    PasswordAuthentication no
    PubkeyAuthentication yes
    ```
    

### 6. 접속 방법

- 대표적으로 아래의 방법이 있음

```powershell
ssh "계정명"@ip -p {{포트번호}}
# 또는
ssh -i "사설키경로" "계정명"@ip -p {{포트번호}}
# WSL을 통해 리눅스로 조작하고 싶으면 위의 방법대로 한 다음 WSL을 실행하던지
# 아니면 아래 명령어 실행
ssh "계정명"@ip -p {{포트번호}} -t "wsl"
```

- ip는 DDNS설정했으면 해당 주소로 접속 가능