# Install Step
## Step1. Set up the repository
#### 1. package index를 업데이트 후 package설치
```shell
 $ sudo apt-get update
 $ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

#### 2. Docker GPG key추가
```shell
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

#### 3. stable한 repository설정

```shell
$ echo \
  "deb [arch=armhf signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

<br>

## 2. Install Docker Engine
#### 2.1. [Docker다운로드]("https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/armhf/")에서 Docker 17.03.0버전을 다운로드 해준다.

#### 2.2. 아래의 명령어를 통해 Docker를 설치한다.
```shell
sudo dpkg -i docker-ce_17.03.0_ce-0_ubuntu-xenial_armhf.deb
```
![](https://images.velog.io/images/seongwon97/post/2cb76818-f818-4371-b9ae-18450c363ff3/01.png)

<br>

## 3. hello-world 이미지를 실행시키며 설치가 잘 되었는지 확인
```
$ sudo docker run hello-world
```
![](https://images.velog.io/images/seongwon97/post/31aec72b-206c-417f-b978-72dee93cb8d3/02.png)