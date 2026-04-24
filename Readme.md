# 🚀 AI Content Studio for Marketing Teams

An automated AI-powered content generation system that transforms a single input into multi-platform social media content with approval workflow, version tracking, and auto-publishing.

---

## 📌 Overview

This project is built to simplify content creation for marketing teams using:

- 🧠 AI (Groq LLM)
- 🧩 Notion (Content Management)
- ⚙️ Make.com (Automation Engine)

From a single Notion input, the system generates content for multiple platforms, tracks versions, allows approval, and automatically publishes content.

---

## ✨ Features

### 🔹 Multi-Platform Content Generation
Generate:
- Blog posts  
- LinkedIn posts  
- Instagram captions  
- Twitter (X) posts  
- Email newsletters  

---

### 🔄 Regenerate Content
- Update inputs → regenerate instantly  
- Maintain tone, audience, and goal consistency  

---

### 🕘 Version History
- Every generation is stored  
- Track all previous outputs  
- Easy comparison of versions  

---

### ✅ Approval Workflow
Content flows through:
Draft → Review → Approved

---

### 📤 Auto Publishing
Once approved:
- Email is sent automatically  
- Content can be pushed to social media  

---

## 🏗️ Architecture

User Input (Notion Form)
        ↓
Notion Database (Content Pipeline)
        ↓
Make.com Automation Trigger
        ↓
Groq API (AI Generation)
        ↓
Structured Content Output (JSON)
        ↓
Stored in Notion (Draft)
        ↓
Review & Approval
        ↓
IF Approved → Send Email / Publish

---

## 🧩 Tech Stack

| Tool | Purpose |
|------|--------|
| Notion | Content database & UI |
| Make.com | Workflow automation |
| Groq API | AI content generation |
| Gmail | Email automation |
| Canva / RenderForm | Visual assets |

---

## 📊 Notion Setup

### Content Pipeline Database

Fields:
- Topic  
- Audience  
- Tone  
- Goal  
- Blog Length  
- Blog Style  
- Status (Draft / Review / Approved)  
- Generated Output  

---

### Version History Database

Fields:
- Version Number  
- Content Relation  
- Output  
- Timestamp  

---

## ⚙️ Make.com Workflow

### Flow:

1. Trigger: Notion (new/updated record)  
2. Send data to Groq API  
3. Generate structured JSON  
4. Save output to Notion  
5. Create version entry  
6. Check Status  
7. If Approved → send email  

---

## 🧠 Example Output Format

```json
{
  "blog": "....",
  "linkedin": ["...", "...", "..."],
  "instagram": ["...", "..."],
  "twitter": ["...", "...", "..."],
  "email": {
    "subject": "...",
    "body": "...",
    "cta": "..."
  }
}
```

---

## 🔁 Regeneration Logic

- Modify input in Notion  
- Automation re-triggers  
- New version is saved  
- Latest output updated  

---

## 📤 Approval Logic

IF Status == "Approved":
    Send Email
    Publish Content
ELSE:
    Stop Workflow

---



## 🔥 Future Improvements

- Direct posting to LinkedIn / Twitter APIs  
- Analytics dashboard  
- AI content scoring  
- Team collaboration  

---

## 👨‍💻 Author

**Abhiman Raj**
**Mritunjay Sahu**  
**Muskaan Ramrakhyani**
**Amartya Madhav Mishra**
**Surya Pratap Singh**

---


