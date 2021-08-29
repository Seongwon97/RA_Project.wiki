## 1. 설치에 필요한 package들 설치
```
$ sudo apt update
$ sudo apt install build-essential
$ sudo apt install pkg-config
$ sudo apt install libnet-dev python-yaml libaio-dev
$ sudo apt install libprotobuf-dev libprotobuf-c-dev protobuf-c-compiler protobuf-compiler python-protobuf libnl-3-dev libcap-dev
```
<br>

## 2. CRIU package 소스코드 다운 및 압축해제
https://download.openvz.org/criu/?C=M;O=A 에서 CRIU버전들 확인 후 설치하고자 하는 버전 다운
```
$ curl -O -sSL http://download.openvz.org/criu/criu-3.11.tar.bz2
$ tar xjf criu-3.11.tar.bz2 
```
<br>

## 3. 다운받은 소스코드로 CRIU설치
```
$ cd criu-3.11
$ make
$ sudo cp ./criu/criu /usr/local/bin
$ cd
```

<br>

## 4. CRIU 설치 확인
CRIU설치를 마치면 설치가 잘 되었는지 코드를 입력하여 확인하여야한다.
아래의 코드를 입력하고 결과가 'Looks good'이 나오면 설치가 잘 된것이다.
```
$ sudo criu check
```
<img src="https://images.velog.io/images/seongwon97/post/f86403a9-a193-4cf0-9560-39d7b166c935/image.png">
