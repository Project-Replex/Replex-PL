# Project Specification : Project REFLEX

**Version:** 1.1
**Date:** 2026-01-12
**Author:** [User Name]
**Target Device:** Xilinx Zynq-7000 SoC (PL Region)

---

## 1. Overview

**Project REFLEX**의 Spine Layer는 자율주행 차량의 물리적 안전을 보장하는 **FPGA 기반의 독립 안전 컨트롤러(Safety Controller)**이다. 본 모듈은 상위 제어기의 상태와 무관하게, **1D LiDAR** 및 초음파 센서 데이터를 직접 처리하여 전방 충돌 위기를 감지하고 물리적 회피 기동을 수행한다.

Zynq-7000의 PL(Programmable Logic) 영역을 사용하여 OS 오버헤드가 없는 **Deterministic Latency(확정적 지연)**를 보장하며, **LSTM 기반의 시계열 위험 예측**을 통해 단순 임계값 제어의 한계를 극복하는 것을 목적으로 한다.

---

## 2. Features

- **Fail-Operational Architecture:** 상위 제어기(NPU)의 신호 두절 시, 즉시 제어권을 회수(Override)하여 독립적인 긴급 제동 수행.
- **1D Distance Tracking:** 1D LiDAR와 초음파 센서의 거리 데이터를 융합하여 전방 장애물과의 상대 거리 및 속도를 초고속으로 추적.
- **Hardware Accelerated LSTM:** 시계열 센서 데이터($d_t, d_{t-1}, ...$) 처리를 위한 경량화된 LSTM Inference Engine 탑재.
- **Strict Timing Guarantee:** 입력부터 제어 출력까지 **1ms 미만**의 처리 속도 보장.
- **Low Power Design:** 소비 전력 **2.0W** 이내 설계 (Dynamic + Static Power)(2.0W for PL Region Only).

---

## 3. Functional Description

### 3.1. Top Block Diagram Concept

FPGA는 외부 센서 및 상위 제어기와 통신하는 **Interface Logic**, 데이터를 분석하는 **Core Logic**, 그리고 모터를 제어하는 **Control Logic**으로 구성된다.

- **Sensor Interface Unit:**
    - **1D LiDAR Driver:** UART 스트림으로 들어오는 거리($D$) 및 신호 강도($Amp$) 데이터를 파싱.
    - **Sonar Driver:** 초음파 센서의 Echo 펄스 폭을 측정하여 거리로 변환.
    - **Sync Logic:** 서로 다른 주기를 가진 두 센서 데이터를 동일한 타임스탬프로 동기화.
- **Spine Core (LSTM Engine):** 동기화된 1D 거리 데이터의 변화율(속도/가속도)을 LSTM으로 분석하여 충돌 예측 시간(TTC) 산출.
- **Safety Arbiter:** 상위 제어기로부터 수신된 Heartbeat 신호와 Spine Core의 위험도를 판단하여 제어 모드(Pass-through vs Override) 결정.
- **Actuator Controller:** 결정된 제어 명령을 모터 및 서보 구동을 위한 PWM 신호로 변환.

### 3.2. Clock Domain

- **System Clock:** 100 MHz (Main Logic & LSTM Core)
- **Sensor Clock:** 50 MHz (LiDAR/Sonar Logic & Debouncing)
- **Interface Clock:** Derived from System Clock (UART Baud Rate Generation)

### 3.3. Reset Strategy

- **Global Reset:** Active Low Asynchronous Reset (`i_rst_n`).
- **Watchdog Reset:** 내부 로직 행(Hang) 감지 시 자체 리셋 수행.

---

## 4. Interface Signal

FPGA Top Module의 물리적 입출력 포트는 다음과 같이 정의한다. 모든 신호 방향은 **FPGA 기준(Input: FPGA로 수신, Output: FPGA에서 송신)**이다.

### **4.1. System & Control**

| **Signal Name** | **Direction** | **Width** | **Description** |
| --- | --- | --- | --- |
| `i_clk` | Input | 1 | 100MHz System Reference Clock |
| `i_rst_n` | Input | 1 | Active Low System Reset |
| `i_mode_sel` | Input | 2 | 동작 모드 설정 (00: Idle, 01: Run, 10: Calib) |

### 4.2. Sensor Interface

| **Signal Name** | **Direction** | **Width** | **Description** |
| --- | --- | --- | --- |
| `i_lidar_rx` | Input | 1 | 1D LiDAR UART Receive Data (Distance) |
| `o_lidar_tx` | Output | 1 | 1D LiDAR UART Transmit Data (Config) |
| `i_sonar_echo` | Input | 1 | Ultrasonic Sensor Echo Pulse |
| `o_sonar_trig` | Output | 1 | Ultrasonic Sensor Trigger Pulse (10us) |
| `i_imu_scl` | Inout | 1 | I2C Clock for IMU |
| `i_imu_sda` | Inout | 1 | I2C Data for IMU |

### 4.3. Host Interface (Connected to NPU)

| **Signal Name** | **Direction** | **Width** | **Description** |
| --- | --- | --- | --- |
| `i_host_tx` | Input | 1 | 주행 제어 명령 수신 (UART) |
| `o_host_rx` | Output | 1 | FPGA 상태 및 센서 데이터 리포트 (UART) |
| `i_host_hb` | Input | 1 | 상위 제어기 동작 확인용 Heartbeat Pulse |
| `o_override_stat` | Output | 1 | 제어권 회수 상태 알림 Flag (High: Override) |

### 4.4. Actuator Output
| **Signal Name** | **Direction** | **Width** | **Description** |
| --- | --- | --- | --- |
| `o_servo_ang` | Output | 16 | Steering Servo Angle Control |
| `o_motor_pwm` | Output | 4 | DC Motor PWM Control Signal |
| `o_motor_dir` | Output | 4 | DC Motor Direction Control |
| `o_brake_led` | Output | 1 | Emergency Braking Indicator |

---

## 5. Performance Requirement

### 5.1. Latency & Timing

- **System Latency:** 센서 데이터 패킷 수신 완료(`RX_DONE`) 후 모터 PWM 듀티비 업데이트(`PWM_UPDATE`)까지 **< 1ms**.
- **Control Loop:** 1D LiDAR의 샘플링 레이트(최대 100Hz)에 맞춰 최소 **10ms** 주기로 제어 루프 갱신 (내부 로직은 1kHz 동작).
- **Timeout Check:** `i_host_hb` 신호가 **50ms** 이상 토글되지 않을 경우 즉시 Override 모드 진입.

### 5.2. Resource Usage

- **Logic Cells:** Zynq-7000 PL 영역 가용 자원의 **60%** 이내 사용 권장 (1D 데이터 처리로 인한 부하 감소 반영).
- **DSP Slices:** LSTM 연산을 위해 가용 자원의 **80%** 이내 할당.

### 5.3 Safety Behavior

- Default Output State: 시스템 리셋(`i_rst_n = 0`) 또는 초기화 중일 때, `o_motor_pwm`은 반드시 Neutral (1.5ms duty) 또는 Brake Mode를 유지하여 급발진을 방지해야 한다.
- Watchdog Reaction: 내부 로직 오류 감지 시, 즉시 Safe State로 천이하고 `o_brake_led`를 점멸한다.

---

## 6. Electrical Specification

- **I/O Voltage:** 3.3V (LVCMOS33)
- **Core Voltage:** 1.0V (VCCINT)
- **Power Consumption:**
    - **Total Power Budget:** **Max 2.0W**
    - Target Dynamic Power: < 1.2W (Optimized for 1D data processing)
- **Operating Temperature:** -40°C ~ +85°C

---

## 7. Development Environment

- **FPGA Board:** Zynq-7000 based Custom/Dev Board.
- **EDA Tool:** AMD Vivado Design Suite.
- **Language:** Verilog HDL / SystemVerilog.
- **Simulation:** Vivado Simulator.
- **Synthesis Strategy:** Power Optimized Strategy (전력 최적화 우선).