<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16222a,100:3a6073&height=180&section=header&text=Criminal%20Record%20System&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Role-based%20record%20management&descAlignY=58" alt="Criminal Record System" />

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**[🚀 Live demo](https://criminal-record-management-system-3d9e.onrender.com/)**

</div>

A web application where different officials manage cases and records according to their role.

> Academic demonstration. Use only made-up data. Records added online are cleared when the free server restarts.

## ✨ Features

| | |
|---|---|
| 🔐 **Roles** | Admin, police, judge, CBI and jail superintendent |
| 📁 **Cases** | File, update, report and attach evidence |
| 🧾 **Records** | Register, search, transfer and track |
| 🤖 **Assistant** | Text help through the Groq API |
| 📄 **Specification** | See `Specifications_sheet.pdf` |

## 🔄 How it works

```mermaid
%%{init: {"layout": "dagre"}}%%
flowchart LR
    A(["Role-based users"]):::input --> B["Express server"]:::process
    B <--> C[("judge_dashboard.db")]:::data
    B <--> D["Groq API"]:::process
    B --> E[/"Cases and records"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
npm install
npm start
```

Open `http://localhost:3000`. To switch on the assistant, set `GROQ_API_KEY` in a `.env` file.

## 🗂️ Directory structure

```text
Criminal-Record-Management-System/
├── public/
│   ├── index.html
│   ├── credentials.js
│   └── dashboard pages (.html)
├── init_db.js
├── judge_dashboard.db
├── package.json
├── server.js
└── Specifications_sheet.pdf
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
