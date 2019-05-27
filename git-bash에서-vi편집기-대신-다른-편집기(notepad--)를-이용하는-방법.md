git bash에서 commit 메세지 편집기 / 코드 편집기 설정방법

[1]
$ git config --global core.editor "'C:\Program Files\Notepad++\notepad++.exe' -m"
로 편집기 경로 설정

[2-1]
$ start notepad++ 파일명

[2-2]
$ alias np='start notepad++'
로 notepad를 여는 변수 np를 설정하여

$ np 파일명