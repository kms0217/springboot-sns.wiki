# 구성

- RDS Mysql 인스턴스를 생성하고 EC2 인스턴스 하나에 jenkins 컨테이너와, 배포 용 컨테이너를 올릴 것이다.
- 보통 하나의 인스턴스 내에서 jenkins와 배포 서버를 동시에 가지고 있지는 않겠지만 프리티어를 사용하기 때문에 2개의 EC2를 사용하면 한 달에  15일밖에 사용할 수 없어 위와 같이 구성을 하였다.

# 설정

### EC2

- EC2는 ubuntu 인스턴스를 생성하였고 인바운드 규칙에 젠킨스와 배포 서버 접근 용 포트 8080, 9091를 허용해 주었다.
- 도커 설치

    ```bash
    sudo apt update
    sudo apt install apt-transport-https ca-certificates curl software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
    sudo apt update
    sudo apt install docker-ce
    ```

- ssh키 생성 및 github에 등록

    ```bash
    sudo ssh-keygen
    ```

    - 생성 된 .ssh/id_rsa.pub 공개키를 프로젝트 repository setting의 deploy key에 추가
- github Webhook설정
    - 푸시 되었을 때 jenkins로 Post request
    - payload url은 <EC2 ip>:8080/github-webhook/
        - jenkins port를 8080으로 열 예정이라 8080으로 설정

### Jenkins

- GIT Repository 설정

    ![https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins1.png](https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins1.png)

- Git Hook

    ![https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins2.png](https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins2.png)

- ssh
    - ssh플러그인 설치 후 global 설정에서 ssh credential등록 후 프로젝트 설정에 build후 ssh로 실행할 명령 작성

    ![https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins3.png](https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins3.png)

- Build

    ![https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins4.png](https://github.com/xcvdv/springboot-sns/blob/master/image/jenkins4.png)

### 배포용 Dockerfile 작성

```docker
FROM openjdk:11
RUN mkdir upload
COPY mygram-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar", "--spring.profiles.active=prod"]
```

### 배포용 script작성

```bash
cp jenkins/workspace/Minsutagram/build/libs/mygram-0.0.1-SNAPSHOT.jar .
docker rm $(docker ps -a -q --filter ancestor="mygram")
docker rmi -f mygram
docker build -t mygram .
docker run -d -p 9091:9091 -v /home/ubuntu/upload:/upload mygram
```

- 이미지 파일을 저장할 디렉토리는 EC2 home/upload로 사용하고, 배포용 컨테이너의 upload 디렉토리를 마운트 시켰다.
- cp jenkins/workspace/Minsutagram/build/libs/mygram-0.0.1-SNAPSHOT.jar . 부분은 jenkins 컨테이너의 jenkins_home 디렉토리를 EC2의 Jenkins로 마운트 시켜 ftp나 docker hub을 사용하지 않고 바로 파일을 가져와 도커 이미지를 만들고 컨테이너를 실행시켰다.

### RDS

- RDS는 Mysql 인스턴스를 생성하였고, 인바운드 규칙에 나의 Local Ip와 EC2의 보안 그룹을 추가해 주었다.

# 이슈

### Gradlew 실행권한 문제

```bash
FATAL: command execution failed 
java.io.IOException: Cannot run program "/var/jenkins_home/workspace/Minsutagram/gradlew" (in directory "/var/jenkins_home/workspace/Minsutagram"): error=13, Permission denied
...
```

- git update-index —chmod=+x gradlew로 github에 올릴 때 실행 권한을 포함해 Push하거나 Jenkins설정에서 gradlew를 실행 파일로 변경 하는 옵션도 존재함

### Jenkins Test Fail문제

```bash
MygramApplicationTests > contextLoads() FAILED
    java.lang.IllegalStateException at DefaultCacheAwareContextLoaderDelegate.java:132
        Caused by: org.springframework.beans.factory.BeanCreationException at AbstractAutowireCapableBeanFactory.java:1786
            Caused by: org.hibernate.service.spi.ServiceException at AbstractServiceRegistryImpl.java:275
                Caused by: org.hibernate.HibernateException at DialectFactoryImpl.java:100
```

- build -x test로 Test를 수행하지 않으면 발생하지 않음
    - contextLoad에서 모든 Bean주입하면서 DB 연결 이 안돼서 발생한 문제
    - 결국 서버 실행했으면 이후에 발생할 문제였음
- Hibernate Exception때문에 DB문제인 줄은 알았지만 DB연결에 문제가 있을 것이라 생각을 못해서 생각보다 해결하는데 오랜 시간이 걸렸음
- RDS EC2설정을 하면서 DB연결은 이미 정상적으로 잘 되는것을 확인 했었는데 EC2 보안 그룹 변경하고 RDS 인바운드 룰을 업데이트 해주지 않아서 생긴 문제였다.

### jar파일 실행 시 DB driver찾지 못하는 문제

- application.yml에 spring.datasource에 driver-class-name설정이 잘못 되어 있어서 생기는 문제
- 애초에 오타로 작성되어 있었고, intellij에서는 driver를 설치 해줘서 해당 부분이 오타여도 잘 실행이 된것

### ResourcesLocation 문제

- application의 upload.path와 제대로 이미지 파일을 추가했는데도 해당 경로로 이미지를 저장하거나 읽어올 때 에러가 발생
- Local 환경인 window에서는 file:/// 와 같이 외부 경로를 추가하였는데 배포 환경인 linux에서는 file:/ 를 사용해야 하기 때문에 발생한 문제였다.
- Profile 어노테이션을 사용해 WebMvcConfigurer를 local, prod별로 따로 작성해주어 해결하였다.

    ```bash
    @Configuration
    public class MvcConfig{

        @Value("${upload.path}")
        private String rootPath;

        @Profile("local")
        @Configuration
        public class LocalMvcConfig implements WebMvcConfigurer {

            @Override
            public void addResourceHandlers(ResourceHandlerRegistry registry) {
                registry
                        .addResourceHandler("/file/**")
                        .addResourceLocations("file:///" + rootPath)
                        .resourceChain(true)
                        .addResolver(new PathResourceResolver());
            }
        }

        @Profile("prod")
        @Configuration
        public class ProdMvcConfig implements WebMvcConfigurer {

            @Override
            public void addResourceHandlers(ResourceHandlerRegistry registry) {
                registry
                        .addResourceHandler("/file/**")
                        .addResourceLocations("file:/" + rootPath)
                        .resourceChain(true)
                        .addResolver(new PathResourceResolver());
            }
        }
    }
    ```

### Jenkins Task가 종료되지 않음

- deploy.sh에서 docker run명령을 실행했기 때문에 jenkins가 연결한 ssh 포그라운드에서 서버가 실행되어 ssh연결 종료가 안되기 때문에 발생한 문제
- deploy.sh에서 docker run 명령에 -d옵션을 추가해 background로 동작하게 변경해서 해결

### Jenkins Fail ssh exit 125

```bash
---> 03697e90d289
Successfully built 03697e90d289
Successfully tagged mygram:latest
e0035f746404514495d4a0fa2710a10200ab8cddb64034198ed9a36cea3ff5f3

[SSH] completed
[SSH] exit-status: 125
```

- 배포 서버는 정상적으로 작동 하고 있지만 연결 끊는 작업이 없어서 생기는 operation canceled 문제 같음
- 기존 deploy.sh코드를 아래처럼 수정

    ```bash
    #!/bin/bash
    echo "> 최신 빌드 파일 복사"
    if cp compose/jenkins/workspace/Minsutagram/build/libs/mygram-0.0.1-SNAPSHOT.jar . ; then
      echo "> 성공"
    else
      echo "> 실패"
      exit 1
    fi

    echo "> 기존 container, image 삭제"
    CONTAINER_ID=`docker ps -a -q --filter ancestor="mygram"`
    if [ ${CONTAINER_ID} ];then
      docker stop ${CONTAINER_ID}
      docker rm ${CONTAINER_ID}
      docker rmi -f mygram
    fi

    echo "> 최신 빌드 파일로 도커 이미지 생성"
    if docker build -t mygram . ; then
      echo "> 성공"
    else
      echo "> 실패"
      exit 1
    fi

    echo "> 최신 도커 이미지로 컨테이너 실행"
    if docker run -d -p 9091:9091 -v /home/ubuntu/upload:/upload mygram ; then
      echo "> 성공"
      exit 0
    else
      echo "> 실패"
      exit 1
    fi
    ```