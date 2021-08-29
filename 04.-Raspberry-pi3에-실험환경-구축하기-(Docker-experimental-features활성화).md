## Step1. daemon.json파일 생성


```
$ sudo nano /etc/docker/daemon.json
```
위의 코드를 통해 daemon.json파일을 먼저 생성한다.
daemon.json은 새로 생서된 파일이라 아무 내용이 없기에 아래의 코드를 붙여넣고 저장을 해준다.

> 
```
{
"experimental": true
}
```

<img src="https://images.velog.io/images/seongwon97/post/dbdaddb8-8e42-4cba-b179-50fb370d6947/4.PNG">

## Step2. Docker Engine을 재시작
아래의 명령어를 통해 Docker Engine을 재시작해준다.
```
$ sudo systemctl restart docker
```

## Step3. Experimental이 활성화되었는지 확인
Experimental이 false에서 true로 바뀌며 활성화되었는지 확인한다.
```
$ docker version
```
<img src="https://images.velog.io/images/seongwon97/post/a06676d4-792a-4b71-968f-c2437c0a79e1/image.png">

<br>

## 🔗 Reference
[1] https://thenewstack.io/how-to-enable-docker-experimental-features-and-encrypt-your-login-credentials/
[2] https://docs.docker.com/engine/reference/commandline/dockerd/
[3] https://github.com/docker/cli/blob/master/experimental/README.md