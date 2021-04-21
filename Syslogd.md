### Syslogd
- 유닉스 시스템은 syslog 표준 API를 통해 커널 및 응용 프로그램에 의해 발생하는 로그를 체계적으로 관리함
- syslog API를 통해 로그를 생성하면 syslogd 데몬 프로세스가 syslog.conf 설정 파일을 참조하여 지정한 로그 파일, 콘솔 또는 외부 서버 등에 로그를 기록함
- syslog API 사용 구문 : syslog(priority, '%s", "로그 문자열")
- /etc/syslog.conf 파일은 시스템 로그 데몬이 실행 될 때 참조되는 로그 설정 파일로서 어떤 로그를 어디에 남길지 로그 저장 규칙이 정의되어 있음
