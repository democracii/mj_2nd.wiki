## PAM(Pluggable Authentication Modules)
- /lib/security 또는 /usr/lib/security 디렉터리에 해당 라이브러리가 저장 
- 로그인이나 ftp 등 각종 프로그램 사용 시 PAM을 통해 인증을 처리함
- 프로그램 개발 시 인증모듈을 별도로 개발하지 않고 플러그인 방식의 PAM 처리함 
- /etc/pam.d 
    - PAM 라이브러리를 이용하는 각 응용 프로그램의 설정 파일이 위치함. 
- /lib/security
    - PAM 라이브러리가 제공하는 다양한 인증 모듈들이 위치함
- /etc/security
    - PAM 모듈 실행에 필요한 추가 설정 파일이 위치함
- type control module-path (module-arguments)
- type : PAM 모듈 종류 
    - account(계정), auth(인증), password(패스워드), session(세션)
- control
    - requisite : 인증 실패 시 즉시 인증 거부
    - required : 인증에 실패하더라도 다음 라인 모듈을 실행하지만 최종 결과는 인증 실패
    - sufficient : 이전에 요청된 모듈이 실패하더라도 여기서 성공하면 PAM은 인증 성공 
    - optional : 모듈의 성공, 실패 결과는 모두 무시됨

### PAM 활용 예
- root 계정의 원격 접속 제한
    - root 계정은 시스템을 관리하는 매우 중요한 계정으로 직접 로그인 가능하면 불법적인 침입자의 목표가 될 수 있으므로 원격 접속을 제한 해야함
    - 관리자에게 부여된 사용자 계정으로 로그인 후 su(switch user) 명령어를 통해서 root 계정으로 로그인 
    - 터미널 접속 시 /etc/securetty 파일에 등록되어 있는 터미널이 아니면 root의 접속을 허용하지 않도록 PAM 설정
        - /etc/securetty 파일 : pam_securetty.so 모듈이 사용하는 파일로 터미널 접속 시 root 접근 권한 설정 파일
- 설정법
    - /etc/pam.d 디렉터리에 있는 remote 서비스 또는 로그인 서비스 설정파일에 아래와 같이 pam_securetty.so 모듈을 추가함
        - auth   required    pam_securetty.so
    - /etc/securetty 파일에 pts/~ 터미널을 모두 제거 또는 주석처리함
        - tty(terminal-teletype) : 서버와 연결된 모니터, 키보드 등을 통해 사용자가 직접 콘솔로 로그인
        - pts(pseudo-terminal, 가상터미널) : Telnet, 터미널 등을 통해 접속하는 가상 터미널을 의미
- /var/log/secure에서 PAM 모듈 로그 확인 가능

#### OS별 PAM 설정
- Solaris 
    - /etc/default/login
    - CONSOLE=/dev/console
    - #을 붙이지 않으면 콘솔에서만 접근이 가능함
- AIX
    -/etc/security/user
    - rlogin = false
- HP-UX
    - /etc/securetty
    - console 라인에 # 주석을 붙이지 않으면 콘솔에서만 접속이 가능함

#### SSH root 원격 접속 제한 설정
- /etc/ssh/sshd_config
- PermitRootLogin no 

### 계정 잠금 임계값 설정 
- 무작위 대입 공격이나 사전 대입 공격 발생 시 암호 입력 실패 횟수 제한
- 권장 5회 아하
- pam_tally2.so 또는 pam_tally.so 모듈 이용
- /etc/pam.d 디렉터리에 있는 system-auth 서비스 설정파일에 아래와 같이 pam_tally2 모듈을 추가함
    - auth   required  pam_tally2.so deny=5, unlock_time=120
        - deny = 5 5회이상 패스워드 잠금
        - unlock_time : 설정된 시간이 지나면 자동 계정 잠금 해제
    - pam_tally2 -u 계정명 : 로그인 실패 횟수 확인
    - pam_tally2 -u 계정명 -r : 로그인 실패 횟수 초기화
    - pam_tally.so 옵션
        - no_magic_root : root 계정은 패스워드 잠금 설정을 적용하지 않음
        - reset : 접속 시도 성공 시 실패한 횟수 초기화

### root 계정 su 제한
- 권한이 없는 일반 계정이 su 명령어를 사용하여 로그인 시도를 하고 패스워드 무작위 대입 공격 등으로 root 권한 취득 할 수 있음
- pam_wheel.so 모듈 사용
- usermod -G wheel mj
    - usermod -G wheel 계정명 명령을 통해 algisa 계정을 wheel 그룹에 추가

