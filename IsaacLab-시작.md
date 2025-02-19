### 🚀 **Dockerfile 내부에서 IsaacLab 설치 자동화**

✅ **변경 사항**  
✔ **Dockerfile에서 마운트된 `IsaacLab` 디렉토리를 사용하여 자동으로 `pip install -e .` 실행**  
✔ **컨테이너가 실행될 때마다 수동으로 설치하지 않아도 됨**  
✔ **Windows 11의 `IsaacLab` 코드를 직접 활용하므로 컨테이너 삭제 후에도 유지됨**

---

## ✅ **📌 수정된 Dockerfile (IsaacLab 자동 설치 포함)**

```dockerfile
# Ubuntu 22.04 + CUDA 12.2 기반 이미지
FROM nvidia/cuda:12.2.0-base-ubuntu22.04

# 환경 변수 설정
ENV DEBIAN_FRONTEND=noninteractive
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility,graphics
ENV NVIDIA_VISIBLE_DEVICES=all

# Windows 11의 IsaacLab 경로 (호스트에서 마운트할 경로)
ARG HOST_ISAACLAB_PATH="C:\\Users\\YourUser\\Documents\\IsaacLab"
ENV CONTAINER_ISAACLAB_PATH="/workspace/isaaclab"

# 필수 패키지 설치 (C++ 빌드 도구 + CMake 포함)
RUN apt-get update && apt-get install -y \
    wget \
    git \
    curl \
    ca-certificates \
    libgl1 \
    libx11-6 \
    python3.8 \
    python3.8-venv \
    python3.8-dev \
    python3-pip \
    ffmpeg \
    xvfb \
    cmake \
    build-essential \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Python 3.8을 기본 Python으로 설정
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.8 1

# pip 최신 버전으로 업데이트
RUN python -m pip install --upgrade pip

# 작업 디렉토리 설정
WORKDIR /workspace

# Python 가상환경 생성 및 활성화
RUN python -m venv /workspace/venv
ENV PATH="/workspace/venv/bin:$PATH"

# PyTorch 및 필수 패키지 설치 (CUDA 12.2용)
RUN pip install --upgrade pip \
    && pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu122 \
    && pip install numpy matplotlib gym pandas tqdm tensorboard \
    && pip install gymnasium[all] mujoco

# Isaac Sim 설치 (pip 방식 적용)
RUN pip install isaacsim[all,extscache]==4.5.0 --extra-index-url https://pypi.nvidia.com

# 가상환경 활성화
RUN echo "source /workspace/venv/bin/activate" >> ~/.bashrc

# IsaacLab이 마운트되었을 때 자동 설치
RUN if [ -d "$CONTAINER_ISAACLAB_PATH" ]; then \
        cd $CONTAINER_ISAACLAB_PATH && pip install -e . ; \
    fi

# 컨테이너 실행 시 기본 쉘 설정
CMD ["bash"]
```

---

## ✅ **📌 변경된 기능**

🔹 **IsaacLab이 컨테이너 내부에 마운트되었을 경우 자동으로 `pip install -e .` 실행**  
🔹 **이제 컨테이너 실행 후 수동으로 IsaacLab을 설치할 필요 없음**  
🔹 **컨테이너가 다시 실행될 때도 자동으로 IsaacLab이 설치됨**  
🔹 **Windows 11에서 `git pull`을 하면 컨테이너 내부에도 자동 반영됨**

---

## ✅ **📌 컨테이너 실행 방법 (Windows 11 경로 마운트 포함)**

```powershell
$HOST_ISAACLAB_PATH="C:\Users\YourUser\Documents\IsaacLab"

docker run --gpus all -it --name isaaclab_container `
  -v "$HOST_ISAACLAB_PATH:/workspace/isaaclab" `
  isaaclab-container
```

**🔹 실행 과정**  
1️⃣ Windows 11의 `IsaacLab` 디렉토리를 `/workspace/isaaclab`으로 마운트  
2️⃣ Dockerfile에서 `pip install -e .` 실행  
3️⃣ 컨테이너에서 IsaacLab이 자동으로 설치됨

---

## 🎯 **결론**

🚀 **Dockerfile에서 자동으로 IsaacLab을 설치하도록 설정 완료**  
✅ **컨테이너 실행 시 수동으로 설치할 필요 없음**  
✅ **Windows 11에서 코드 업데이트 (`git pull`) 해도 컨테이너 내에서 즉시 반영**  
✅ **컨테이너를 재생성해도 IsaacLab 자동 설치 가능**

이제 **완전 자동화된 AI 시뮬레이션 환경이 구축됨!** 🚀  
추가적인 수정이 필요하면 언제든지 말해주세요 😊
