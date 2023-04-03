## Python Wiki에 오신 것을 환영합니다.

### 해당 프로젝트 시작 전 준비사항

1. [파이썬 다운로드](https://www.python.org/downloads/)에서 파이썬 설치
2. 가상환경 설정 (virtualenv 외 다른 가상환경을 사용하여도 무방합니다.)   
   ex) pyenv( 3.8에서 제거 ), venv, pyenv-virtualenv ...
```sh
# 가상환경 설치 (가상환경명은 보통 venv를 사용합니다.)
User $ pip3 install virtualenv virtualenvwrapper
User $ python3 -m virtualenv --python=python3 가상환경명

# Window 실행
User $ cd venv/Scripts
User $ activate

# Mac 실행
User $ source 가상환경명/bin/activate
```