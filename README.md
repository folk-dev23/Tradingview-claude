# 📡 วิธีเชื่อม Claude กับ TradingView — คู่มือฉบับสมบูรณ์

> คู่มือสำหรับผู้เริ่มต้น ไม่ต้องมีพื้นฐานด้านโปรแกรมมิ่ง · Windows 11 · June 2026

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?style=flat&logo=windows)
![Claude Desktop](https://img.shields.io/badge/Claude-Desktop-CC785C?style=flat)
![เวลา](https://img.shields.io/badge/ใช้เวลา-~15_นาที-10b981?style=flat)
![ฟรี](https://img.shields.io/badge/ค่าใช้จ่าย-ฟรี-success?style=flat)

---

## 📋 สารบัญ

- [มี 2 วิธีหลัก](#-มี-2-วิธีหลัก)
- [ข้อดีและข้อควรรู้](#-ข้อดีและข้อควรรู้)
- [วิธีที่ 1 — TradingView MCP](#-วิธีที่-1--tradingview-mcp-แนะนำ)
  - [Phase 1 — ติดตั้ง uv](#phase-1--ติดตั้ง-uv-~5-นาที)
  - [Phase 2 — ติดตั้ง Package](#phase-2--ติดตั้ง-tradingview-mcp-package-~3-นาที)
  - [Phase 3 — แก้ไข Config](#phase-3--แก้ไข-config-ของ-claude-desktop-~5-นาที)
  - [Phase 4 — ทดสอบ](#phase-4--restart-และทดสอบ-~2-นาที)
- [วิธีที่ 2 — Claude Code + CDP](#️-วิธีที่-2--claude-code--cdp)
- [ตัวอย่าง Prompt ที่ใช้ได้](#-ตัวอย่าง-prompt-ที่ใช้ได้)
- [แก้ปัญหาที่พบบ่อย](#-แก้ปัญหาที่พบบ่อย)
- [แหล่งข้อมูล](#-แหล่งข้อมูล)

---

## 🗂 มี 2 วิธีหลัก

| วิธี | ทำอะไรได้ | ความยาก | เหมาะกับ |
|---|---|---|---|
| **TradingView MCP** | ราคา real-time, backtest, สแกนหุ้น, sentiment | ⭐ ง่าย | ✅ มือใหม่ |
| **Claude Code + CDP** | วาด chart, Pine Script, watchlist, ควบคุม TradingView จริง | ⭐⭐⭐ ปานกลาง | ผู้ใช้ขั้นสูง |

> **แนะนำ:** เริ่มจากวิธีที่ 1 ก่อน ง่ายกว่า เสถียรกว่า และเหมาะกับมือใหม่ที่สุด

---

## ✅ ข้อดีและข้อควรรู้

### ข้อดี
- ไม่ต้องรู้ code ก็ใช้ได้ — ถามภาษาพูดได้เลย
- ประหยัดเวลาวิเคราะห์ตลาด
- ไม่มีค่าใช้จ่ายเพิ่ม (ถ้ามี Claude Pro อยู่แล้ว)
- ตั้งค่าครั้งเดียว ใช้ได้ตลอด

### ⚠️ ข้อควรระวัง
- ราคาอาจมี delay เล็กน้อย ไม่เหมาะกับการเทรดเร็วมาก
- Claude อาจวิเคราะห์ผิดได้ — **ต้องตัดสินใจลงทุนด้วยตัวเองเสมอ**
- ต้องมี internet ตลอดเวลา

---

## 📡 วิธีที่ 1 — TradingView MCP (แนะนำ)

### สิ่งที่ทำได้
- ดูราคา real-time (หุ้น, crypto, forex)
- Backtest กลยุทธ์ 6 แบบ — RSI, Bollinger, MACD, EMA Cross, Supertrend, Donchian
- สแกนหุ้น/crypto ที่ oversold, breakout, trending
- วิเคราะห์ sentiment จาก Reddit + ข่าว
- Market snapshot (S&P500, BTC, VIX, ทองคำ ฯลฯ)

---

### Phase 1 — ติดตั้ง uv (~5 นาที)

> **uv** คือโปรแกรมช่วยติดตั้ง tool ต่างๆ บน Windows คล้ายกับ App Store แต่ทำงานผ่าน PowerShell

**Step 1 — เปิด PowerShell แบบ Administrator**

กด `Windows + S` → พิมพ์ `PowerShell` → คลิกขวา → เลือก **"Run as administrator"**

> ⚠️ ต้องเปิดแบบ Administrator เท่านั้น ถ้าเปิดแบบปกติจะติดตั้งไม่ได้

**Step 2 — รันคำสั่งติดตั้ง uv**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

รอจนขึ้นข้อความว่าติดตั้งสำเร็จ (ประมาณ 1-2 นาที)

**Step 3 — Reload PATH**

แทน `ชื่อUser` ด้วยชื่อ Windows ของคุณ

```powershell
$env:Path = "C:\Users\ชื่อUser\.local\bin;$env:Path"
```

> 💡 **วิธีดูชื่อ User ของตัวเอง:** พิมพ์ `echo $env:USERNAME` แล้วกด Enter

**Step 4 — ตรวจสอบว่าติดตั้งสำเร็จ**

```powershell
uvx --version
```

- ✅ ถ้าขึ้นเลข version เช่น `0.5.x` = สำเร็จ ไปขั้นตอนถัดไปได้เลย
- ❌ ถ้าขึ้น error ให้ลอง restart PowerShell แล้วทำ Step 3 ใหม่

---

### Phase 2 — ติดตั้ง TradingView MCP Package (~3 นาที)

**Step 5 — รันคำสั่งติดตั้ง**

```powershell
uv tool install --python 3.13 tradingview-mcp-server
```

รอจนติดตั้งเสร็จ อาจใช้เวลา 2-3 นาที ขึ้นอยู่กับความเร็ว internet

---

### Phase 3 — แก้ไข Config ของ Claude Desktop (~5 นาที)

**Step 6 — เปิดไฟล์ Config**

เปิด Claude Desktop → คลิก **Settings** → เลือก **Developer** → กด **"Edit Config"**

> 💡 ถ้าหาไม่เจอ ลองไปที่โฟลเดอร์นี้โดยตรง:
> ```
> C:\Users\ชื่อUser\AppData\Local\Packages\Claude_...\LocalCache\Roaming\Claude\
> ```

**Step 7 — แก้ไขไฟล์ `claude_desktop_config.json`**

ลบเนื้อหาเดิมออกทั้งหมด แล้ววาง code ด้านล่างนี้แทน โดยแทน `ชื่อUser` ด้วยชื่อ Windows ของคุณ

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "C:\\Users\\ชื่อUser\\.local\\bin\\uvx.exe",
      "args": [
        "--python", "3.13",
        "--from", "tradingview-mcp-server",
        "tradingview-mcp"
      ]
    }
  }
}
```

> ⚠️ ต้องใช้ backslash คู่ `\\` ในไฟล์ JSON เสมอ ห้ามใช้ `\` เดี่ยว

**Step 8 — Save ไฟล์**

กด `Ctrl + S` แล้วปิด Notepad

---

### Phase 4 — Restart และทดสอบ (~2 นาที)

**Step 9 — Restart Claude Desktop**

มองหาไอคอน Claude ที่ **System Tray** (มุมขวาล่างของหน้าจอ) → คลิกขวา → เลือก **Quit** → เปิดใหม่

> ⚠️ ต้องปิดจาก System Tray เท่านั้น ถ้ากด X แค่อย่างเดียวโปรแกรมยังทำงานอยู่

**Step 10 — ตรวจสอบสถานะ**

เปิด Claude Desktop → Settings → Developer

- ✅ ต้องเห็น **`tradingview: running`** สีเขียว = เชื่อมต่อสำเร็จแล้ว!
- ❌ ถ้าขึ้น error ให้ตรวจสอบ path ในไฟล์ config ว่าชื่อ user ถูกต้องไหม

---

### ⏱ สรุปเวลารวม — วิธีที่ 1

| Phase | รายละเอียด | เวลา |
|---|---|---|
| Phase 1 | ติดตั้ง uv | ~5 นาที |
| Phase 2 | ติดตั้ง TradingView MCP Package | ~3 นาที |
| Phase 3 | แก้ไข Config | ~5 นาที |
| Phase 4 | Restart และทดสอบ | ~2 นาที |
| **รวม** | | **~15 นาที** |

---

## 🖥️ วิธีที่ 2 — Claude Code + CDP

> ⚠️ วิธีนี้ต้องมี TradingView Desktop แบบ subscription และมีความซับซ้อนกว่า แนะนำให้ทำวิธีที่ 1 ก่อน

### สิ่งที่ทำได้
- วาด support/resistance บน chart จริง
- เปลี่ยน symbol และ timeframe อัตโนมัติ
- เขียนและ compile Pine Script
- จัดการ watchlist และตั้ง alerts
- Layout หลาย chart พร้อมกัน (2x2, 3x1 ฯลฯ)
- Replay mode

### Prerequisites
- TradingView Desktop (ต้องมี subscription)
- Node.js 18+
- Git
- Claude Code

### ขั้นตอนหลัก

```powershell
# Step 1 - ติดตั้ง Node.js จาก https://nodejs.org แล้วตรวจสอบ
node --version

# Step 2 - ติดตั้ง Git
winget install --id Git.Git -e --source winget

# Step 3 - Clone repo
cd C:\Users\ชื่อUser
git clone https://github.com/tradesdontlie/tradingview-mcp.git
cd tradingview-mcp

# Step 4 - ติดตั้ง dependencies
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
npm install

# Step 5 - ติดตั้ง Claude Code
npm install -g @anthropic-ai/claude-code

# Step 6 - Add MCP config
claude mcp add tradingview-cdp node C:\Users\ชื่อUser\tradingview-mcp\src\server.js
```

### ทุกครั้งที่ต้องการใช้งาน

ต้องทำ 2 ขั้นตอนนี้ **ทุกครั้ง** (ห้ามเปิด TradingView จาก shortcut ปกติ)

```powershell
# 1. เปิด TradingView พร้อม debug port (แทน [VERSION] ด้วยเลข version จริง)
Start-Process "C:\Program Files\WindowsApps\TradingView.Desktop_[VERSION]_x64__n534cwy3pjxzj\TradingView.exe" -ArgumentList "--remote-debugging-port=9222"

# 2. เปิด Claude Code
cd C:\Users\ชื่อUser\tradingview-mcp
claude
```

> 💡 **วิธีหา VERSION:** รัน `Get-AppxPackage -Name "*TradingView*" | Select-Object InstallLocation`

---

## 💬 ตัวอย่าง Prompt ที่ใช้ได้

### วิธีที่ 1 — TradingView MCP
```
Give me a market snapshot right now
```
```
Backtest RSI strategy on BTC-USD for 1 year
```
```
Screen for oversold crypto on Binance
```
```
Analyze XAUUSD with technical + sentiment + news
```
```
Compare all 6 strategies on AAPL
```
```
วิเคราะห์ทองคำตอนนี้ให้หน่อย
```

### วิธีที่ 2 — Claude Code + CDP
```
Analyze my current chart and create a trading plan with entry, SL and TP
```
```
Draw a horizontal support line at the most recent swing low
```
```
Write a Pine Script RSI divergence indicator and compile it
```
```
Set up a 2x2 grid with XAUUSD, BTCUSD, EURUSD, US30
```

---

## 🔧 แก้ปัญหาที่พบบ่อย

| ปัญหา | วิธีแก้ |
|---|---|
| `uvx` ไม่รู้จัก / command not found | ลอง reload PATH ใน Step 3 อีกครั้ง หรือ restart PowerShell |
| tradingview ไม่ขึ้นสีเขียวใน Settings | ตรวจสอบไฟล์ JSON ว่าชื่อ user ถูกต้อง และ backslash เป็น `\\` ทุกอัน |
| Claude ตอบว่าไม่มีข้อมูล | ลอง restart Claude Desktop และตรวจสอบว่า internet เชื่อมต่ออยู่ |
| ติดตั้งไม่ได้ แจ้ง permission error | ตรวจสอบว่าเปิด PowerShell แบบ Administrator |

---

## 📚 แหล่งข้อมูล

- 📦 TradingView MCP (market data): [github.com/atilaahmettaner/tradingview-mcp](https://github.com/atilaahmettaner/tradingview-mcp)
- 🖥️ TradingView CDP (chart control): [github.com/tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp)
- 🔧 uv installer: [astral.sh/uv](https://astral.sh/uv)

---

> ⚠️ **Disclaimer:** คู่มือนี้เป็นข้อมูลทางการศึกษาเท่านั้น ไม่ใช่คำแนะนำทางการเงิน โปรดตัดสินใจลงทุนด้วยตัวเองเสมอ

---

*เขียนจากประสบการณ์จริง · Windows 11 · Claude Desktop Pro · June 2026*
