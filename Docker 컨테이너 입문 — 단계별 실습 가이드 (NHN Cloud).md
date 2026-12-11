# Docker 컨테이너 입문 — 단계별 실습 가이드

NHN Cloud 환경 · IT 운영 담당자용 · 강의 시간 3시간 중 실습 약 100분

## 0. 이 가이드 사용법

- 강의 슬라이드의 **LAB 1\~5** 표시와 이 가이드의 번호가 일치합니다.
- 코드 블록의 명령은 그대로 복사해서 실행합니다. `<꺾쇠>` 로 표시된 값은 본인 값으로 바꿉니다.
- `$` 로 시작하는 줄은 Linux 터미널, `PS>` 로 시작하는 줄은 Windows PowerShell(관리자) 입니다. 명령을 붙여넣을 때는 `$` 와 `PS>` 는 제외합니다.
- 콘솔 메뉴 이름은 NHN Cloud(공공기관용) 버전에 따라 조금 다를 수 있습니다. 화면과 다르면 강사에게 알려 주세요.

### 실습 일정

| 시간 | 실습 | 내용 | 소요 |
| --- | --- | --- | --- |
| 0:25 | Lab 1 | Linux 인스턴스 생성, SSH 접속, Docker 설치 | 25분 |
| 0:50 | Lab 2 | Windows 인스턴스 생성, RDP 접속, Docker 설치 | 15분 |
| 1:15 | Lab 3 | 기본 Docker 명령 (이미지, 컨테이너, 볼륨, 네트워크, Dockerfile) | 40분 |
| 2:15 | Lab 4 | Docker Hub에 push / pull | 15분 |
| 2:30 | Lab 5 | NHN Container Registry(NCR)에 push / pull | 25분 |

### 실습에 사용하는 포트

| 포트 | 용도 | 사용 Lab |
| --- | --- | --- |
| TCP 22 | SSH (Linux 접속) | Lab 1 |
| TCP 3389 | RDP (Windows 접속) | Lab 2 |
| TCP 8080 \~ 8084 | 컨테이너 웹 서비스 확인 | Lab 2\~5 |

### 사전 준비물

1. NHN Cloud 계정과 프로젝트 (Instance, VPC, Container Registry 생성 권한)
2. SSH 클라이언트 (Windows PowerShell, macOS/Linux 터미널, 또는 PuTTY)
3. RDP 클라이언트 (Windows: 원격 데스크톱 연결 `mstsc`)
4. Docker Hub 계정 (https://hub.docker.com 가입, 이메일 인증 완료)

---

## Lab 1. Linux 서버에 Docker 설치

목표: Ubuntu 인스턴스를 만들고 SSH로 접속한 뒤 Docker Engine을 설치하고 `hello-world` 를 실행합니다.

### 1-1. 인스턴스 생성

1. NHN Cloud 콘솔에 로그인합니다.
2. **Compute > Instance** 로 이동합니다. 서비스가 활성화되어 있지 않으면 활성화합니다.
3. **인스턴스 생성** 을 클릭하고 아래와 같이 입력합니다.

| 항목 | 값 |
| --- | --- |
| 인스턴스 이름 | `docker-linux-<본인이름>` |
| 가용성 영역 | 아무 영역 |
| 이미지 | 공개 이미지 > **Ubuntu Server 22.04 LTS** |
| 인스턴스 타입 | vCPU 2 / 메모리 4GB 이상 |
| 블록 스토리지 | 기본값 (루트 스토리지) |
| 키 페어 | **키 페어 생성** 클릭 → 이름 `MyKey` → 개인 키(`MyKey.pem`) 다운로드 |
| 네트워크 | VPC와 서브넷 선택 |
| Floating IP | **사용** (인스턴스 생성 후 외부 접속에 필요) |
| 보안 그룹 | 아래 1-2 참조 |

> 개인 키 파일은 **다시 내려받을 수 없습니다.** 분실하지 않도록 안전한 위치에 보관하세요.

### 1-2. 보안 그룹 설정

인스턴스에 연결할 보안 그룹의 **인바운드 규칙** 에 아래를 추가합니다. 가능하면 소스를 본인 PC의 공인 IP로 제한합니다.

| 프로토콜 | 포트 | 소스 | 용도 |
| --- | --- | --- | --- |
| TCP | 22 | 내 IP (또는 강사 안내 대역) | SSH |
| TCP | 8080 \~ 8084 | 내 IP | 실습용 웹 서비스 |

4. 인스턴스 생성을 완료하고 상태가 **Active** 가 될 때까지 기다립니다.
5. 인스턴스 목록에서 연결된 **Floating IP** 주소를 확인해 메모합니다. (**Network > Floating IP** 메뉴에서도 확인할 수 있습니다.)

### 1-3. SSH 접속

macOS / Linux / Windows PowerShell:

```bash
# 키 파일 권한 설정 (macOS/Linux 필수)
chmod 600 MyKey.pem

# 접속 (Ubuntu 이미지의 기본 계정은 ubuntu)
ssh -i MyKey.pem ubuntu@<Floating IP>
```

- 처음 접속하면 호스트 지문 확인 질문이 나옵니다. `yes` 를 입력합니다.
- Windows에서 PuTTY를 사용한다면 PuTTYgen으로 `MyKey.pem` 을 `.ppk` 로 변환한 뒤 PuTTY의 **Connection > SSH > Auth** 에 지정하고, 사용자 이름은 `ubuntu` 로 입력합니다.

접속에 성공하면 OS를 확인합니다.

```bash
cat /etc/os-release
```

**접속이 안 될 때 점검 순서**

1. Floating IP가 인스턴스에 연결되어 있는가
2. 보안 그룹에 TCP 22 인바운드가 허용되어 있는가
3. `MyKey.pem` 권한이 600인가 (`ls -l MyKey.pem`)
4. 계정명이 `ubuntu` 인가

### 1-4. Docker Engine 설치 (apt 저장소 방식)

```bash
# 1) 사전 패키지
sudo apt-get update
sudo apt-get install -y ca-certificates curl

# 2) Docker 공식 GPG 키 등록
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 3) Docker apt 저장소 등록
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4) 패키지 설치
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

서비스 상태를 확인합니다. `active (running)` 이면 정상입니다.

```bash
sudo systemctl status docker --no-pager
```

> 빠른 대안: `curl -fsSL https://get.docker.com | sudo sh` 편의 스크립트로도 설치할 수 있지만, 운영 환경에서는 위의 apt 저장소 방식을 권장합니다.

### 1-5. 설치 확인과 권한 설정

```bash
# Client 와 Server 정보가 모두 출력되어야 정상
sudo docker version

# sudo 없이 docker 를 쓰도록 현재 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER
# 로그아웃 후 다시 로그인

# 첫 컨테이너 실행
docker run hello-world
```

**기대 결과**: `Hello from Docker!` 메시지가 출력됩니다.

```bash
# 종료된 컨테이너와 받아 둔 이미지 확인
docker ps -a
docker images
```

> 보안 참고: docker 그룹에 속한 사용자는 사실상 root 권한을 가집니다. 운영 서버에서는 필요한 계정에만 부여하세요.

**체크포인트**: `docker version` 에 Client와 Server가 모두 보이고, `hello-world` 가 실행되었다면 Lab 1 완료입니다.

---

## Lab 2. Windows Server에 Docker 설치

목표: Windows Server 인스턴스에 RDP로 접속해 Docker Engine을 설치하고 Windows 컨테이너를 실행합니다.

> 핵심 개념: Windows Server에서는 일반적으로 **Windows 컨테이너만** 실행합니다. `nginx`, `ubuntu` 같은 Linux 이미지는 Linux 서버에서 실행하세요.

### 2-1. 인스턴스 생성

1. **Compute > Instance > 인스턴스 생성** 으로 이동합니다.
2. 아래와 같이 입력합니다.

| 항목 | 값 |
| --- | --- |
| 인스턴스 이름 | `docker-win-<본인이름>` |
| 이미지 | 공개 이미지 > **Windows Server** (2019 이상, 2022 권장) |
| 인스턴스 타입 | vCPU 2 이상 / 메모리 8GB 이상 권장 |
| 키 페어 | Lab 1의 `MyKey` 재사용 가능 |
| Floating IP | 사용 |
| 보안 그룹 | TCP 3389 (RDP), TCP 8080 인바운드 허용 |

> Windows 이미지는 첫 부팅과 초기 설정에 시간이 걸립니다. 상태가 Active가 된 뒤에도 접속까지 몇 분 더 걸릴 수 있습니다.

### 2-2. 관리자 비밀번호 확인과 RDP 접속

1. 인스턴스 상세 화면에서 **비밀번호 확인** 기능을 사용해 `Administrator` 비밀번호를 확인합니다. 키 페어의 개인 키(`MyKey.pem`) 가 필요합니다. (콘솔 버전에 따라 메뉴 이름이 다를 수 있습니다.)
2. Windows PC에서 **원격 데스크톱 연결**(`mstsc`)을 실행합니다.
3. 컴퓨터에 Floating IP, 사용자 이름에 `Administrator` 를 입력하고 비밀번호를 입력합니다.
4. 인증서 경고가 나오면 계속 진행합니다.

### 2-3. Docker 설치 (관리자 PowerShell)

시작 메뉴에서 **PowerShell을 관리자 권한으로 실행** 한 뒤 아래를 입력합니다.

```powershell
# Microsoft가 제공하는 설치 스크립트 내려받기
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/microsoft/Windows-Containers/Main/helpful_tools/Install-DockerCE/install-docker-ce.ps1" -o install-docker-ce.ps1

# 실행 (Containers 기능 설치, 필요 시 재부팅)
.\install-docker-ce.ps1
```

- 스크립트가 Containers 기능을 설치한 뒤 **재부팅** 될 수 있습니다. 재부팅 후 다시 RDP로 접속해 **같은 스크립트를 한 번 더 실행** 하면 Docker Engine 설치가 이어집니다.
- Windows Server에는 Docker Desktop이 아니라 **Docker Engine** 을 서비스로 설치합니다.

설치를 확인합니다.

```powershell
Get-Service docker
docker version
```

### 2-4. 첫 Windows 컨테이너 실행

호스트 OS 버전에 맞는 태그를 사용합니다. (Windows Server 2022 → `ltsc2022`, 2019 → `ltsc2019`)

```powershell
# 호스트 OS 빌드 확인
[System.Environment]::OSVersion.Version

# 작은 베이스 이미지 받기
docker pull mcr.microsoft.com/windows/nanoserver:ltsc2022

# 컨테이너 실행 후 자동 삭제
docker run --rm mcr.microsoft.com/windows/nanoserver:ltsc2022 cmd /c echo Hello from Windows container

docker images
```

**선택 실습 — IIS 웹 서버** (이미지가 수 GB 이므로 시간이 오래 걸립니다. 강사가 미리 받아 두었다면 바로 실행됩니다.)

```powershell
docker run -d --name iis -p 8080:80 mcr.microsoft.com/windows/servercore/iis:windowsservercore-ltsc2022
```

브라우저에서 `http://<Windows Floating IP>:8080` 으로 접속해 IIS 기본 페이지를 확인한 뒤 정리합니다.

```powershell
docker rm -f iis
```

**Windows 컨테이너 주의점**

- 호스트와 이미지의 OS 빌드가 맞아야 프로세스 격리로 실행됩니다. 다르면 Hyper-V 격리가 필요하며, 클라우드 VM에서는 중첩 가상화 지원 여부를 확인해야 합니다.
- `nanoserver` 는 작고 `servercore` 는 호환성이 높지만 수 GB 입니다.

**체크포인트**: `Hello from Windows container` 가 출력되면 Lab 2 완료입니다.

---

## Lab 3. 기본 Docker 명령 (Linux 서버)

목표: 이미지와 컨테이너의 기본 수명 주기를 직접 다루고, 볼륨·네트워크·Dockerfile까지 실습합니다. Lab 3은 **Lab 1의 Linux 서버**에서 진행합니다.

### 3-1. 이미지 받기와 조회

```bash
docker pull nginx:1.27
docker pull alpine
docker images
docker image inspect nginx:1.27 | head -20
docker history nginx:1.27
```

- `docker pull` 출력의 각 줄이 **레이어** 하나입니다. 이미 있는 레이어는 `Already exists` 로 건너뜁니다.
- 이미지 이름 구조: `[레지스트리/][네임스페이스/]이름[:태그]` 예) `docker.io/library/nginx:1.27`
- 태그를 생략하면 `latest` 입니다. 운영 환경에서는 **버전 태그를 고정**하세요.

### 3-2. nginx 컨테이너 실행과 포트 매핑

```bash
docker run -d --name web -p 8080:80 nginx:1.27
docker ps
curl http://localhost:8080
```

- 브라우저에서 `http://<Linux Floating IP>:8080` 으로 접속합니다. 보안 그룹에 TCP 8080이 허용되어 있어야 합니다.
- `-p 호스트포트:컨테이너포트` 순서입니다.

**기대 결과**: `Welcome to nginx!` 페이지가 보입니다.

### 3-3. 상태 확인 · 로그 · 컨테이너 접속

```bash
docker ps -a
docker logs -f web          # Ctrl+C 로 로그 보기 종료 (컨테이너는 계속 실행)
docker exec -it web bash    # 컨테이너 안으로 들어가기
```

컨테이너 안에서 다음을 실행하고 `exit` 로 빠져나옵니다.

```bash
ls /usr/share/nginx/html
hostname
exit
```

호스트에서 컨테이너의 프로세스와 자원 사용량을 확인합니다.

```bash
docker inspect web | less
docker stats --no-stream
ps aux | grep "nginx: master"
```

**관찰 포인트**: 컨테이너 안의 nginx가 호스트의 `ps` 에도 일반 프로세스로 보입니다. 컨테이너는 **격리된 프로세스**입니다.

### 3-4. 중지 · 재시작 · 삭제

```bash
docker stop web
docker ps -a                # STATUS 가 Exited 로 표시
docker start web
docker restart web
docker rm -f web            # 실행 중이어도 강제 삭제
docker container prune      # 중지된 컨테이너 일괄 삭제 (y 입력)
```

- `docker stop` 은 SIGTERM을 보내고 기본 10초 안에 종료되지 않으면 SIGKILL을 보냅니다.
- `rm` 은 컨테이너, `rmi` 는 이미지를 삭제합니다.
- 디스크가 부족하면 `docker system df` 로 사용량을 확인합니다.

### 3-5. 볼륨과 바인드 마운트

**(1) 바인드 마운트 — 호스트 폴더를 컨테이너에 연결**

```bash
mkdir -p ~/html && echo '<h1>Hello Docker</h1>' > ~/html/index.html

docker run -d --name web2 -p 8081:80 \
  -v ~/html:/usr/share/nginx/html:ro nginx:1.27

curl localhost:8081

# 호스트에서 파일을 수정하면 컨테이너 재생성 없이 즉시 반영
echo '<h1>Changed!</h1>' > ~/html/index.html
curl localhost:8081
```

**(2) 네임드 볼륨 — 컨테이너를 지워도 데이터 유지**

```bash
docker volume create appdata
docker run --rm -v appdata:/data alpine sh -c 'echo saved > /data/a.txt'
docker run --rm -v appdata:/data alpine cat /data/a.txt
docker volume ls
```

**기대 결과**: 두 번째 컨테이너는 이미 삭제된 첫 번째 컨테이너가 쓴 `saved` 를 읽어 냅니다.

정리합니다.

```bash
docker rm -f web2
docker volume rm appdata
```

### 3-6. 환경 변수와 컨테이너 간 통신

```bash
# 환경 변수 전달
docker run --rm -e GREETING=hello alpine sh -c 'echo $GREETING'

# 사용자 정의 네트워크 만들기
docker network create lab-net

# 같은 네트워크에 서버 컨테이너 실행
docker run -d --name api --network lab-net nginx:1.27

# 클라이언트 컨테이너에서 이름(api)으로 접근
docker run --rm --network lab-net curlimages/curl -s http://api
```

**기대 결과**: nginx 환영 페이지의 HTML이 출력됩니다. 컨테이너 이름이 사용자 정의 네트워크의 내장 DNS로 IP로 변환되었기 때문입니다. 기본 `bridge` 네트워크에서는 이 이름 해석이 동작하지 않습니다.

```bash
docker rm -f api
docker network rm lab-net
```

### 3-7. Dockerfile로 이미지 만들기

```bash
mkdir ~/myapp && cd ~/myapp
echo '<h1>My first image</h1>' > index.html

cat > Dockerfile <<'EOF'
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
EOF

docker build -t myweb:1.0 .
docker images myweb
docker run -d --name myweb -p 8082:80 myweb:1.0
curl localhost:8082
docker history myweb:1.0
```

**기대 결과**: `My first image` 가 출력되고, `docker history` 에 `COPY` 로 만든 새 레이어가 맨 위에 보입니다.

| Dockerfile 지시어 | 역할 |
| --- | --- |
| `FROM` | 베이스 이미지 지정 |
| `COPY` / `ADD` | 파일을 이미지에 복사 |
| `RUN` | 빌드 중 명령 실행 (레이어 생성) |
| `ENV` | 환경 변수 설정 |
| `EXPOSE` | 사용 포트 문서화 |
| `CMD` / `ENTRYPOINT` | 컨테이너 시작 시 실행할 명령 |

**체크포인트**: `myweb:1.0` 이미지가 있고 `myweb` 컨테이너가 8082 포트로 응답하면 Lab 3 완료입니다. 이 이미지를 Lab 4, 5에서 사용하므로 **삭제하지 마세요.**

---

## Lab 4. Docker Hub에 이미지 올리기

목표: Lab 3에서 만든 `myweb:1.0` 을 Docker Hub에 push하고, 로컬 이미지를 지운 뒤 다시 pull해서 실행합니다.

### 4-1. 준비

1. https://hub.docker.com 에서 계정을 만들고 이메일 인증을 완료합니다.
2. **Account settings > Personal access tokens** 에서 토큰을 생성합니다. 권한은 **Read & Write** 로 합니다.
3. 토큰은 생성 시 **한 번만 표시**되므로 바로 복사해 안전한 곳에 보관합니다. 화면 공유나 문서에 노출하지 마세요.
4. (선택) **Repositories > Create repository** 로 `myweb` 저장소를 미리 만들 수 있습니다. 만들지 않아도 첫 push 때 자동 생성됩니다.

> Docker Hub 사용 한도(공식 문서 기준): 익명 사용자는 IP당 6시간 100회, 로그인한 개인 계정은 6시간 200회 pull 한도가 있습니다. 개인 계정은 비공개 저장소를 1개까지 만들 수 있습니다. 한도는 정책에 따라 바뀔 수 있습니다.

### 4-2. login · tag · push

```bash
# Password 에는 비밀번호 대신 Access Token 을 입력
docker login -u <DockerHub-ID>

# 같은 이미지에 Docker Hub 용 이름을 하나 더 붙임 (복사가 아님)
docker tag myweb:1.0 <DockerHub-ID>/myweb:1.0

docker push <DockerHub-ID>/myweb:1.0
```

- Docker Hub 웹의 **Repositories > myweb > Tags** 에서 `1.0` 태그가 보이는지 확인합니다.

### 4-3. 로컬 이미지를 지우고 다시 받아 검증

```bash
docker rm -f myweb
docker rmi <DockerHub-ID>/myweb:1.0 myweb:1.0
docker images myweb                         # 아무것도 없어야 함

docker pull <DockerHub-ID>/myweb:1.0
docker run -d --name myweb-hub -p 8083:80 <DockerHub-ID>/myweb:1.0
curl localhost:8083
```

**기대 결과**: `My first image` 가 출력됩니다. 이미지가 Docker Hub에서 내려와 실행된 것입니다.

**체크포인트**: push → 삭제 → pull → 실행까지 성공하면 Lab 4 완료입니다.

```bash
docker rm -f myweb-hub
docker logout
```

---

## Lab 5. NHN Container Registry(NCR) 사용

목표: NCR에 프라이빗 레지스트리를 만들고 인증키를 발급받아 이미지를 push / pull합니다.

> 메뉴 위치와 레지스트리 주소 형식은 NHN Cloud(공공기관용) 콘솔과 공식 문서 기준으로 확인하세요. 아래 `<레지스트리 주소>` 는 콘솔의 레지스트리 상세 정보에 표시되는 주소입니다.

### 5-1. 레지스트리 생성

1. 콘솔에서 **Container > NHN Container Registry(NCR) > 관리** 로 이동합니다. 서비스가 비활성이면 활성화합니다.
2. **레지스트리 생성** 을 클릭하고 레지스트리 이름을 입력해 생성합니다.
3. 생성된 레지스트리를 선택해 **레지스트리 주소(URI)** 를 확인하고 메모합니다. Private URI는 **기본 정보** 탭에서 확인할 수 있습니다.

### 5-2. User Access Key 발급

NCR에 로그인할 때 사용자 이름은 **User Access Key ID**, 비밀번호는 **Secret Access Key** 입니다.

1. 콘솔 우측 상단의 **유저 메뉴**에서 **API 보안 설정** 으로 이동합니다.
2. **User Access Key ID** 를 생성합니다. (NHN Cloud 계정 또는 IAM 계정당 최대 5개까지 생성할 수 있습니다.)
3. 발급된 Access Key ID와 Secret Access Key를 **안전하게 보관**합니다.

### 5-3. login · tag · push

Linux 서버에서 실행합니다.

```bash
docker login <레지스트리 주소>
# Username: <User Access Key ID>
# Password: <Secret Access Key>
# Login Succeeded 가 나오면 성공

docker tag myweb:1.0 <레지스트리 주소>/myweb:1.0
docker push <레지스트리 주소>/myweb:1.0
```

- Lab 4에서 `myweb:1.0` 을 삭제했다면 3-7의 빌드 명령으로 다시 만듭니다.
- NCR 콘솔의 이미지 목록에 `myweb` 와 태그 `1.0` 이 보이는지 확인합니다.

### 5-4. pull로 검증

```bash
docker rmi <레지스트리 주소>/myweb:1.0 myweb:1.0
docker pull <레지스트리 주소>/myweb:1.0
docker run -d --name fromncr -p 8084:80 <레지스트리 주소>/myweb:1.0
curl localhost:8084
```

**기대 결과**: `My first image` 가 출력됩니다.

정리하고 로그아웃합니다. `docker login` 은 자격증명을 `~/.docker/config.json` 에 저장하므로 실습이 끝나면 반드시 로그아웃하세요.

```bash
docker rm -f fromncr
docker logout <레지스트리 주소>
```

### 5-5. (선택) 심화

- **다른 서버에서 pull**: 짝 실습자의 Linux 서버에서 같은 이미지를 pull합니다. 이것이 실무의 "빌드 서버 → NCR → 운영 서버" 배포 흐름입니다.
- **Windows 서버에서 NCR 사용**: Windows 서버에서 `nanoserver` 이미지를 같은 방식으로 tag → push → pull 합니다. (Linux 이미지는 Windows 서버에서 실행할 수 없습니다.)
- **Private URI**: 같은 NHN Cloud 내부망에서 Private URI로 접근합니다. 사용 전 **호스트 등록** 이 필요하므로 공식 가이드의 해당 절차를 따릅니다.

**체크포인트**: NCR에 push → 로컬 삭제 → pull → 실행까지 성공하면 Lab 5 완료입니다.

---

## 부록 A. 실습 후 정리

```bash
# 모든 컨테이너 중지·삭제
docker rm -f $(docker ps -aq)

# 사용하지 않는 이미지·네트워크·캐시 정리 (y 입력)
docker system prune -a

# 사용량 확인
docker system df
```

비용이 계속 발생하지 않도록 NHN Cloud 콘솔에서 다음을 정리합니다.

1. 실습용 **인스턴스 삭제** (Linux, Windows)
2. 사용하지 않는 **Floating IP 반환**
3. NCR의 실습 이미지와 **레지스트리 삭제**
4. 발급한 **User Access Key 삭제** 또는 비활성화
5. Docker Hub의 **Access Token 폐기**

## 부록 B. 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `permission denied ... /var/run/docker.sock` | 현재 사용자가 docker 그룹이 아님 | `sudo usermod -aG docker $USER` 후 재로그인 |
| `port is already allocated` | 호스트 포트를 이미 사용 중 | `-p` 의 호스트 포트 변경, 또는 기존 컨테이너 중지 |
| `The container name "/web" is already in use` | 같은 이름의 컨테이너가 존재 | `docker rm -f web` |
| 컨테이너가 바로 `Exited` | 메인 프로세스가 종료됨 | `docker logs <이름>` 확인, 프로세스를 포그라운드로 실행 |
| `no space left on device` | 이미지·볼륨 누적 | `docker system df` 확인 후 `docker system prune` |
| 브라우저에서 접속 불가 | 보안 그룹에 포트가 없음 | NHN Cloud 보안 그룹에 해당 TCP 포트 인바운드 추가 |
| `toomanyrequests` (pull 한도) | Docker Hub 익명 pull 한도 초과 | `docker login` 후 재시도, 시간이 지난 뒤 재시도 |
| `unauthorized` (push/pull) | 로그인 실패 또는 만료 | 올바른 Access Key와 Secret Key로 `docker login` 다시 수행 |
| Windows에서 이미지 실행 오류 | 호스트와 이미지 OS 버전 불일치 | 호스트에 맞는 `ltsc2019` / `ltsc2022` 태그 사용 |
| SSH `Permission denied (publickey)` | 키 파일 또는 계정 문제 | `chmod 600`, 계정명 `ubuntu` 확인 |

## 부록 C. 명령어 치트시트

| 목적 | 명령 |
| --- | --- |
| 이미지 받기 | `docker pull 이름:태그` |
| 이미지 목록 | `docker images` |
| 컨테이너 실행 | `docker run -d --name N -p H:C 이미지` |
| 실행 중 목록 | `docker ps` (`-a` 전체) |
| 로그 보기 | `docker logs -f N` |
| 컨테이너 접속 | `docker exec -it N bash` |
| 중지 / 시작 | `docker stop N` / `docker start N` |
| 삭제 | `docker rm -f N` / `docker rmi 이미지` |
| 이미지 빌드 | `docker build -t 이름:태그 .` |
| 태그 추가 | `docker tag 원본 새이름` |
| 로그인 / 로그아웃 | `docker login 주소` / `docker logout 주소` |
| 업로드 / 다운로드 | `docker push 이름` / `docker pull 이름` |
| 정리 / 용량 | `docker system prune` / `docker system df` |

`N` = 컨테이너 이름 또는 ID, `H` = 호스트 포트, `C` = 컨테이너 포트

## 부록 D. 참고 자료

- Docker 공식 문서: docs.docker.com
- Docker Hub 사용량·한도: docs.docker.com/docker-hub/usage
- Windows 컨테이너 시작하기: learn.microsoft.com 의 Windows Containers "Get started: Prep Windows for containers"
- NHN Cloud(공공기관용) NCR 사용 가이드: docs.gov-nhncloud.com
