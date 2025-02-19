🎯 Dockerfile  [Ubuntu x Anaconda]

# Ubuntu 22.04 기반 이미지 사용
FROM ubuntu:22.04

# 환경 변수 설정
ENV DEBIAN_FRONTEND=noninteractive
ENV PATH="/opt/conda/bin:$PATH"

# 필수 패키지 설치
RUN apt-get update && apt-get install -y \
    wget \
    bzip2 \
    ca-certificates \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# 최신 Anaconda 다운로드 및 설치
RUN wget -O /tmp/anaconda.sh https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Linux-x86_64.sh \
    && bash /tmp/anaconda.sh -b -p /opt/conda \
    && rm -rf /tmp/anaconda.sh \
    && /opt/conda/bin/conda clean -afy

# Conda 초기화 (bash 및 zsh 지원)
RUN /opt/conda/bin/conda init bash && \
    /opt/conda/bin/conda init zsh

# 기본 쉘을 Bash로 설정
SHELL ["/bin/bash", "-c"]

# 컨테이너 시작 시 Conda 활성화
RUN echo "source /opt/conda/bin/activate" >> ~/.bashrc

# 작업 디렉토리 설정
WORKDIR /workspace

# 컨테이너 시작 시 Bash 실행
CMD ["bash"]
🎯 Ubuntu-Anaconda Docker 이미지 빌드 후 해야 할 일

​

Dockerfile 작성 → Ubuntu 22.04 + Anaconda 설치

Docker 이미지 빌드(Dockerfile 경로에서) → docker build -t ubuntu-anaconda .

Docker 컨테이너 실행 → docker run -it --name anaconda_container ubuntu-anaconda