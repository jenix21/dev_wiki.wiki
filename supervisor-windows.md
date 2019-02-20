supervisor 는 windows 에서 동작하지 않는다. (pwd 같은 패키지를 제공하지 않음)

### cygwin

#### easy_install 설치
```
$> wget https://pypi.python.org/packages/2.7/s/setuptools/setuptools-0.6c11-py2.7.egg#md5=fe1f997bc722265116870bc7919059ea
$> sh setuptools-0.6c11-py2.7.egg
```

#### pip 설치
```
$> easy_install pip
```
#### supervisor 설치
```
$> pip install supervisor
```
### 서비스 등록하기
```
sc create supervisord binpath= "c:/cygwin/bin/python.exe c:/cygwin/lib/python2.7/site-packages/supervisor/supervisord.py -n -c c:/cygwin/home/Naver/supervisor/supervisord.conf" displayname= "supervisord" depend= Tcpip start= auto
```
"=" 다음에 공백이 들어가야함.


### 서비스 삭제하기
```
sc delete supervisord
```
### supervisor 설정

supervisord.conf
```
; supervisor config file

[unix_http_server]
file=/var/run/supervisor.sock   ; (the path to the socket file)
chmod=0700                       ; sockef file mode (default 0700)

[supervisord]
;logfile=/var/log/supervisord.log ; (main log file;default $CWD/supervisord.log)
;pidfile=/var/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
;childlogdir=/var/log/supervisor            ; ('AUTO' child log dir, default $TEMP)

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///var/run/supervisor.sock ; use a unix:// URL  for a unix socket

; The [include] section can just contain the "files" setting.  This
; setting can list multiple files (separated by whitespace or
; newlines).  It can also contain wildcards.  The filenames are
; interpreted as relative to this file.  Included files *cannot*
; include files themselves.

[include]
files = /home/Naver/supervisor/conf.d/*.conf

```
conf.d/buildbot.conf
```
[program:buildbot]
command=c:/Python27/Scripts/buildslave start slave
directory=c:/_buildbot/
user=Naver
autostart=true
autorestart=true
stdout_logfile=c:/_buildbot/buidlbot.log
redirect_stderr=true

```

### 참고
[is there windows analog to supervisord](http://stackoverflow.com/questions/7629813/is-there-windows-analog-to-supervisord)