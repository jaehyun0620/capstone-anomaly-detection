# capstone-anomaly-detection

# 적응형 이상탐지 시스템

> MCU 온디바이스 추론 기반 산업 설비 이상탐지

---

## 프로젝트 개요

기존 고정 임계값 기반 이상탐지 시스템은 온도·부하 등 환경 변화로 인해 정상 상태임에도 오경보(False Alarm)를 발생시키는 문제가 있습니다.

본 프로젝트는 **MCU 환경에서 동적 임계값과 절대 상한선(Hard Limit)을 병행하는 이중 구조**를 설계하고, 경량 모델 3종의 성능과 자원 트레이드오프를 실험적으로 검증합니다.

---

## 핵심 목표

- 환경 변화(온도·부하)로 인한 **오경보(False Alarm) 감소**
- 장기 노후화(Threshold Drift)로 인한 **실제 이상 미감지 방지**
- **MCU 온디바이스 추론** 가능한 경량 구조 실증
- **실시간 웹 대시보드**를 통한 모니터링 및 이상 알림

---

## 차별점

기존 Drift 대응 연구들은 **서버·클라우드 환경을 가정**합니다.

본 프로젝트는 MCU라는 메모리·연산 제약 환경에서, 오경보를 줄이는 **동적 임계값**과 노후화로 인한 기준 완화를 방지하는 **절대 상한선(Hard Limit)** 을 병행하는 이중 구조를 새롭게 설계합니다.

또한 경량 모델 3종(EWMA / Isolation Forest / LSTM Autoencoder)의 성능과 자원 트레이드오프를 실험적으로 비교·검증합니다.

| 구분        | 기존 연구           | 본 프로젝트                        |
| ----------- | ------------------- | ---------------------------------- |
| 실행 환경   | 서버 / 클라우드     | MCU 온디바이스                     |
| 임계값 방식 | 고정 또는 단순 동적 | 동적 임계값 + Hard Limit 이중 구조 |
| Drift 대응  | 미흡                | 장기 추세 감시 구조 병행           |
| 모니터링    | 별도 구성 필요      | 실시간 웹 대시보드 통합            |

---

## 시스템 구조

```
[센서 (MPU-6050)]
       ↓
[MCU 실시간 추론]
  ├── EWMA 동적 임계값 (오경보 감소)
  ├── Hard Limit (노후화 대응)
  └── 이상 감지 결과
       ↓
[IoT 통신 (Wi-Fi/MQTT)]
       ↓
[Firebase 클라우드 (데이터 저장)]
       ↓
[웹 대시보드 (React + Recharts)]
  ├── 실시간 진동 RMS 그래프
  ├── 동적 임계값 시각화
  ├── 이상 감지 알림 (정상 / 이상 )
  └── 오경보 횟수 카운터
```

---

## 웹 모니터링 대시보드

실시간으로 센서 데이터와 이상탐지 결과를 확인할 수 있는 웹 대시보드를 제공합니다.

**주요 기능**

- 실시간 진동 RMS 그래프
- 동적 임계값 변화 시각화 (임계값이 실시간으로 조정되는 것을 확인 가능)
- 이상 감지 시 즉시 알림
- 오경보 횟수 및 감지 이력 기록

**기술 구성**

- Firebase Realtime Database — 실시간 데이터 저장 및 동기화
- React + Recharts — 대시보드 UI 및 그래프
- Firebase Hosting — 웹 배포

---

## 사용 모델

| 모델             | 역할                     | MCU 포팅 방식        |
| ---------------- | ------------------------ | -------------------- |
| EWMA             | 베이스라인 + 동적 임계값 | C 코드 직접 구현     |
| Isolation Forest | 주력 모델                | micromlgen 자동 변환 |
| LSTM Autoencoder | 성능 상한 비교           | ONNX 변환            |

---

## 기술 스택

### 미정

| 분류     | 기술                       |
| -------- | -------------------------- |
| 딥러닝   | PyTorch                    |
| 머신러닝 | scikit-learn               |
| MCU 포팅 | ONNX, micromlgen           |
| IoT 통신 | MQTT                       |
| 백엔드   | Firebase Realtime Database |
| 프론트   | React, Recharts            |
| 배포     | Firebase Hosting           |
| 하드웨어 | STM32F7, MPU-6050          |

---

## 폴더 구조

```
capstone-anomaly-detection/
├── data/              # CWRU 데이터셋 및 실측 데이터
├── models/            # 모델 코드 (EWMA, IF, LSTM AE)
├── experiments/       # 실험 결과 및 성능 비교
├── mcu/               # MCU 포팅 코드
├── notebooks/         # Jupyter 분석 노트북
├── dashboard/         # React 웹 대시보드
├── environment.yml    # Anaconda 환경 파일
└── README.md
```

---

## 환경 세팅

### 1. 저장소 클론

```bash
git clone https://github.com/jaehyun0620/capstone-anomaly-detection.git
cd capstone-anomaly-detection
```

### 2. Anaconda 환경 생성

> Anaconda가 없으면 [anaconda.com/download](https://www.anaconda.com/download) 에서 먼저 설치

```bash
conda env create -f environment.yml
conda activate capstone
```

### 3. 작업 시작 전 항상

```bash
git pull
```

### 4. 작업 후 올리기

```bash
git add .
git commit -m "작업 내용 간단히 적기"
git push
```

---

## 📊 평가 지표

### 미정

- **FAR** (False Alarm Rate) — 오경보 비율
- **Precision** — 정밀도
- **Recall** — 재현율
- **F1-Score** — 종합 성능
- **추론 속도** (ms) — MCU 온디바이스 성능
- **메모리 사용량** (KB) — RAM/Flash

---

## 🗓️ 일정

### 미정

| 주차     | 내용                                  |
| -------- | ------------------------------------- |
| 1~2주차  | 환경 세팅, 데이터 분석, EWMA 구현     |
| 3주차    | **주제 발표**                         |
| 4~5주차  | IF, LSTM AE 구현 및 성능 비교         |
| 6~7주차  | MCU 포팅, 실측 데이터 검증            |
| 8주차    | **중간 발표**                         |
| 9~12주차 | 웹 대시보드 개발,추가개발 보고서 작성 |
| 13주차   | **최종 발표**                         |

---

## 👥 팀원

### 미정

| 역할                          | 담당 |
| ----------------------------- | ---- |
| 팀장 / 알고리즘 / 웹 대시보드 | -    |
| 실험 / 검증                   | -    |
| 임베디드 / MCU                | -    |

---

## 📎 참고 자료
