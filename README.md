<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="09-25 — Embedded Control, Custom PCBs &amp; Local-First AI Tooling" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</div>

<br />

> Building across the hardware–software boundary — from bare-metal MCU control loops, sensor drivers, and custom 4-layer PCBs to local-first cross-platform apps and verifiable AI tooling.
>
> 专注 **软硬结合工程实践**：底层覆盖 MCU 闭环控制、外设驱动与多层 PCB 设计；上层覆盖本地优先跨端应用、离线数据同步与可控的 AI 工具链。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tracks-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/tracks-light.svg" />
    <img alt="Dual-Track Architecture: Embedded &amp; Hardware + Apps &amp; AI Tooling" src="./assets/tracks-dark.svg" width="100%" />
  </picture>
</div>

---

## Featured Works · 代表项目

### 01 · Embedded Systems & Hardware · 嵌入式与硬件控制

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/09-25/m0-line-tracing-car">m0-line-tracing-car</a></strong> &nbsp; <code>Open Source</code><br />
      <sub>TI MSPM0G3507 8-Channel Line-Tracing Robot &amp; PCB</sub>
      <br /><br />
      Firmware &amp; EasyEDA Pro expansion board for an 8-channel line-tracing robot: <code>RUN / TRACK / TURN</code> state machine, dual-wheel encoder feedback, ICM42688 IMU (software SPI), SSD1306 OLED menu, selectable TB6612 / DRV8701 drivers (20 kHz PWM, 10 ms loop), PowerShell static verification, and a browser speed-profile simulator.
      <br /><br />
      <sub>TI MSPM0G3507 八路循迹小车开源工程：状态机循迹、双编码器与 IMU 反馈、OLED 调参菜单、双驱动编译期切换、嘉立创扩展板与仿真验证脚本。</sub>
      <br /><br />
      <code>C</code> <code>MSPM0G3507</code> <code>ICM42688</code> <code>EasyEDA Pro</code> <code>PowerShell</code>
    </td>
    <td width="50%" valign="top">
      <strong>ESP32-S3 Matrix Suite &amp; Custom PCBs</strong> &nbsp; <code>Firmware · Android · PCB</code><br />
      <sub>8×8 WS2812 Control System &amp; 4-Layer Circular Boards</sub>
      <br /><br />
      End-to-end LED matrix stack combining GPIO8 ESP32-S3 firmware (Wi-Fi AP provisioning + HTTP &amp; USB OTG JSONL dual channels) with a Capacitor Android controller featuring real-time animations and Chinese font rasterization; alongside custom 4-layer 65 mm / 55 mm ESP32-S3 PCBs (dual-mic acoustic layout, length-matched USB-C routing, inner GND plane).
      <br /><br />
      <sub>ESP32-S3 8×8 WS2812 软硬一体灯控（Wi-Fi / USB OTG 双通道、手机字体栅格化与动效）及自研 4 层圆形 ESP32-S3 电路板设计。</sub>
      <br /><br />
      <code>C/C++</code> <code>ESP32-S3</code> <code>PlatformIO</code> <code>Capacitor</code> <code>4-Layer PCB</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Vision-Guided Ball-on-Beam Car</strong> &nbsp; <code>Competition Build</code><br />
      <sub>Closed-Loop Visual Tracking &amp; Balance Control</sub>
      <br /><br />
      Multi-MCU motion control system pairing STM32F405, MSPM0G3507, and MaixCAM2. Built CRC-8 verified UART coordinate framing, anti-windup position PID with deadzone and slew-rate limiting, stepper drive APIs, and a custom 12V / 5V / 3.3V multi-rail control board.
      <br /><br />
      <sub>车载视觉反馈滚球控制系统：UART + CRC-8 视觉帧协议、抗积分饱和位置 PID、步进定位封装与多路供电控制板软硬件联调。</sub>
      <br /><br />
      <code>C</code> <code>STM32F405</code> <code>MSPM0G3507</code> <code>MaixCAM2</code> <code>PID</code> <code>CRC-8</code>
    </td>
    <td width="50%" valign="top">
      <strong>Desktop Laser Engraver</strong> &nbsp; <code>Mechatronics Build</code><br />
      <sub>GRBL Controller &amp; XY Motion Calibration</sub>
      <br /><br />
      Independent hardware build covering control-board soldering, mechanical assembly, wiring harness integration, GRBL 1.1h firmware flashing, and repeatable XY motion calibration (steps/mm, acceleration, feed rates, and G-code pipeline via LaserGRBL).
      <br /><br />
      <sub>独立制作桌面激光雕刻与 XY 运动控制设备：完成控制板焊接、整机装配、GRBL 1.1h 固件配置与步距/加减速参数标定。</sub>
      <br /><br />
      <code>GRBL 1.1h</code> <code>G-code</code> <code>XY Motion</code> <code>USB Serial</code>
    </td>
  </tr>
</table>

### 02 · Local-First Apps & AI Tooling · 跨端应用与 AI 工具

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Work Desktop (<code>workbench</code>)</strong> &nbsp; <code>Private Repo · Web + Android</code><br />
      <sub>Local-First Schedule &amp; Study Workbench</sub>
      <br /><br />
      Zero-dependency Web PWA &amp; Capacitor Android app for schedules, tasks, habits, and logs. Parses HTML, XLSX, CSV, PDF, and ICS timetables with conflict checks and snapshots; supports week parity, makeup classes, native reminders, optional GitHub Gist sync, and a confirmation-gated natural-language schedule command hub.
      <br /><br />
      <sub>本地优先跨端课程表与学习工作台（Web PWA + Android）：多格式教务导入、单双周与调课处理、本地通知、可选 Gist 同步及受控指令中枢。</sub>
      <br /><br />
      <code>JavaScript</code> <code>PWA</code> <code>Capacitor 7</code> <code>Android</code> <code>Gist Sync</code>
    </td>
    <td width="50%" valign="top">
      <strong>AI Usage Ledger</strong> &nbsp; <code>Local Desktop · Extension</code><br />
      <sub>Privacy-First Local AI Token Auditor</sub>
      <br /><br />
      Windows desktop utility (PySide6 + SQLite, zero cloud upload) that audits verifiable token counts from local Codex / Claude Code session logs and CSV/JSON billing exports, paired with an opt-in local-paired Chromium extension using offline <code>tiktoken</code> to clearly separate verified vs. estimated usage.
      <br /><br />
      <sub>本地优先 AI 用量账本桌面端（纯本地 SQLite），区分「可核实日志用量」与「扩展估算用量」，支持离线 tokenizer 与账单核验导入。</sub>
      <br /><br />
      <code>Python</code> <code>PySide6</code> <code>SQLite</code> <code>Chromium Ext</code> <code>tiktoken</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>EBOX Component Inventory</strong> &nbsp; <code>Local-First PWA</code><br />
      <sub>Electronic Parts Search &amp; Stock Manager</sub>
      <br /><br />
      Offline-capable component manager built with React, TypeScript, and Dexie (IndexedDB). Normalizes part numbers for exact/prefix/keyword ranking, tracks barcode &amp; manual stock events transactionally with undo support, and provides encrypted WebDAV sync with conflict handling.
      <br /><br />
      <sub>电子元器件检索与库存管理 PWA：型号规范化排序检索、扫码入库与事务化库存日志、IndexedDB 离线存储及加密 WebDAV 同步。</sub>
      <br /><br />
      <code>React</code> <code>TypeScript</code> <code>Vite</code> <code>IndexedDB</code> <code>WebDAV</code>
    </td>
    <td width="50%" valign="top">
      <strong>Team File Hub</strong> &nbsp; <code>Full-Stack · AI Search</code><br />
      <sub>Multi-Workspace File Collaboration Platform</sub>
      <br /><br />
      Collaborative file workbench featuring space-scoped RBAC, resumable chunked uploads, SHA-256 integrity deduplication with ref-counted deletion, recycle bin &amp; expiring shares, plus LLM natural-language-to-structured query translation with deterministic local rule fallback.
      <br /><br />
      <sub>多人文件协作工作台：空间级权限校验、分片续传与 SHA-256 去重、回收站与限时分享，以及大模型自然语言条件解析与本地规则回退。</sub>
      <br /><br />
      <code>Python</code> <code>JavaScript</code> <code>SQLite</code> <code>HTTP API</code> <code>LLM Query</code>
    </td>
  </tr>
</table>

---

## Tech Stack · 技术栈

| Domain · 方向 | Core Tools & Technologies · 核心技术 |
| :--- | :--- |
| **Embedded & MCU** | `C` `C++` `TI MSPM0G3507` `STM32F103 / F405` `ESP32-S3` `CCS Theia` `STM32 HAL` `PlatformIO` |
| **Control & Hardware** | `Position PID` `State Machines` `Encoder Feedback` `20 kHz PWM` `UART + CRC-8` `I²C / SPI` `EasyEDA Pro` `GRBL` |
| **Cross-Platform & Web** | `JavaScript` `TypeScript` `React` `Vite` `HTML5 / CSS3` `PWA / Service Worker` `Capacitor (Android)` `IndexedDB` |
| **Python, Data & AI** | `Python` `PySide6` `SQLite` `Structured LLM Output` `Local Rule Fallback` `Chromium Extensions` `PowerShell` `Git` |

---

## Engineering Notes · 工程原则

- **Deterministic & Verifiable** — Favor explicit state machines, CRC-checked wire protocols, static pinmap checks, and reproducible build/verification scripts over guesswork.
- **Local-First by Default** — Keep user data on device (`SQLite` / `IndexedDB` / `LocalStorage`) with transparent, opt-in sync and zero silent telemetry.
- **Guarded AI Integration** — Constrain LLM outputs into validated schemas, confirm state-mutating actions, and always maintain a deterministic local fallback.
