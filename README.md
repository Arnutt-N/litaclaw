# LitaClaw - Web UI for Lita Assistant

🌐 Open WebUI สำหรับให้คนอื่นมาใช้ Lita ได้ผ่านเว็บ

## 🚀 Quick Start

### 1. Clone & Setup

```bash
cd /data/Organization/ToppLab/apps/litaclaw

# สร้าง .env จาก template
cp .env.example .env
```

### 2. แก้ไข `.env`

เลือก LLM Provider ที่ต้องการใช้:

```env
# ใส่ API Key ของคุณ
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxx

# เลือก provider ( uncomment ที่ต้องการ )
# Qwen (แนะนำสำหรับภาษาไทย)
OPENAI_API_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
DEFAULT_MODEL=qwen-turbo
```

### 3. รัน

```bash
docker-compose up -d
```

### 4. เข้าใช้งาน

เปิด browser: **http://localhost:3000**

- ครั้งแรกจะให้สร้าง admin account
- หลังจากนั้นคนอื่นสามารถ signup ได้

---

## 📋 Features

| Feature | รายละเอียด |
|---------|-----------|
| 💬 **Chat Interface** | แชทแบบ ChatGPT |
| 📝 **Chat History** | บันทึกประวัติการแชท |
| 👥 **Multi-user** | รองรับหลายคน |
| 🔐 **Authentication** | Login/Signup |
| 🎨 **Customizable** | ปรับแต่งได้ |
| 📎 **File Upload** | อัปโหลดไฟล์แนบ |
| 🌙 **Dark Mode** | โหมดมืด |
| 📱 **Mobile Ready** | รองรับมือถือ |

---

## 🔧 Configuration

### รองรับ LLM Providers

| Provider | Base URL | Model แนะนำ |
|----------|----------|-------------|
| **Qwen** | `dashscope.aliyuncs.com` | qwen-turbo |
| **GLM** | `open.bigmodel.cn` | glm-4-flash |
| **Kimi** | `api.moonshot.cn` | moonshot-v1-8k |
| **DeepSeek** | `api.deepseek.com` | deepseek-chat |
| **MiniMax** | `api.minimax.chat` | abab6.5s-chat |
| **OpenAI** | `api.openai.com` | gpt-4o-mini |
| **Ollama** | `localhost:11434` | llama3.2 |

---

## 🌐 Deploy to Production

### ใช้ Nginx + SSL

```yaml
# เพิ่มใน docker-compose.yml
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
```

### Environment Variables สำหรับ Production

```env
WEBUI_URL=https://lita.yourdomain.com
ENABLE_SIGNUP=false  # ปิด signup ถ้าต้องการ
DEFAULT_USER_ROLE=user
```

---

## 📁 Project Structure

```
litaclaw/
├── docker-compose.yml     # Docker services
├── .env.example           # Environment template
├── config/
│   └── model_config.json  # Available models
└── README.md              # This file
```

---

## 🔗 Links

- [Open WebUI GitHub](https://github.com/open-webui/open-webui)
- [Open WebUI Docs](https://docs.openwebui.com)

---

## 📝 Notes

- ข้อมูลผู้ใช้เก็บใน SQLite (`open-webui-data` volume)
- สามารถเปลี่ยนเป็น PostgreSQL ได้ถ้าต้องการ
- รองรับการเชื่อมต่อกับ OpenClaw API ได้

---

*Created by Lita ✨*
