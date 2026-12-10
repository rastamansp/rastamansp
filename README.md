# Pedro Almeida

Fundador da **RastaWorks Solutions** e do ecossistema **[GWAN Cloud](https://gwan.cloud)**: dezenas de produtos web e de IA que rodam numa infraestrutura própria, operada e documentada por mim.

Trabalho de ponta a ponta. Escrevo a especificação (SDD + OpenSpec), construo a API e o front, cuido da infraestrutura e coloco em produção. A inferência de IA roda **na minha própria GPU**, com workers que puxam jobs por fila, em vez de depender só de API de nuvem.

---

## 🚀 Stack

### Frontend
![React](https://img.shields.io/badge/-React-61DAFB?style=for-the-badge&logo=react&logoColor=000)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=fff)
![Vite](https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=fff)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=fff)
![shadcn/ui](https://img.shields.io/badge/-shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=fff)
![Expo](https://img.shields.io/badge/-Expo-000020?style=for-the-badge&logo=expo&logoColor=fff)

### Backend
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=fff)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=fff)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=fff)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=fff)
![TypeORM](https://img.shields.io/badge/-TypeORM-FE0803?style=for-the-badge&logo=typeorm&logoColor=fff)
![Socket.IO](https://img.shields.io/badge/-Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=fff)

### Dados, filas e infraestrutura
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=fff)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=for-the-badge&logo=redis&logoColor=fff)
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=fff)
![MinIO](https://img.shields.io/badge/-MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=fff)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=fff)
![Traefik](https://img.shields.io/badge/-Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=fff)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=000)

### IA
![Claude](https://img.shields.io/badge/-Claude-D97757?style=for-the-badge&logo=claude&logoColor=fff)
![Ollama](https://img.shields.io/badge/-Ollama-000000?style=for-the-badge&logo=ollama&logoColor=fff)
![Hugging Face](https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=fff)
![pgvector](https://img.shields.io/badge/-pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=fff)

---

## 🧠 No ar no GWAN Cloud

| Produto | O que faz |
|---|---|
| **[Gwan Booker](https://booker.gwan.cloud)** | Venda de shows para produtor com vários artistas: CRM, pipeline kanban, proposta com aceite por link e conversa pelo WhatsApp com sugestão de resposta por IA |
| **[Gwan Generative](https://generative.gwan.cloud)** | Estúdio de texto, imagem, vídeo e áudio por créditos, com a geração rodando numa GPU local (ComfyUI + LLM) |
| **[Gwan Closer](https://closer.gwan.cloud)** | CRM conversacional para quem vende pelo WhatsApp, com envio em lote e classificação de conversa |
| **[Gwan Games](https://games.gwan.cloud)** | Jogos multiplayer em que a TV é o palco e o celular de cada jogador é o controle |
| **[Gwan AR](https://ar.gwan.cloud)** | Foto vira modelo 3D (TRELLIS na GPU) e cenas do Blender editadas por conversa com um agente |

### Como é construído
- **Workers de GPU puxam jobs por fila.** O servidor publica no RabbitMQ e a máquina com GPU consome. Quando chega job, o worker é ligado sob demanda.
- **Tudo começa por especificação.** Cada app tem SDD e mudanças controladas com OpenSpec antes de virar código.
- **Infraestrutura compartilhada:** Traefik com SSL automático, PostgreSQL + pgvector, Redis, RabbitMQ e MinIO, com deploy por Portainer.
- **Dado sensível fica dentro de casa.** Voz-para-texto, texto-para-voz e classificação de conversa rodam em modelos locais.

---

## 📌 Áreas de foco

- Produtos SaaS e multi-tenant
- Arquitetura de backend e sistemas distribuídos
- IA aplicada com inferência local (LLM, visão, voz, 3D)
- Infraestrutura self-hosted e DevOps
- Desenvolvimento orientado a especificação

---

## 📊 GitHub

![Top linguagens](https://github-readme-stats.vercel.app/api/top-langs/?username=rastamansp&layout=compact&langs_count=6&theme=tokyonight&cache_seconds=1800)
![Estatísticas](https://github-readme-stats.vercel.app/api?username=rastamansp&show_icons=true&count_private=true&theme=tokyonight&cache_seconds=1800)

---

## 🤝 Contato

[![Site](https://img.shields.io/badge/-gwan.cloud-000000?style=for-the-badge&logo=googlechrome&logoColor=fff)](https://gwan.cloud)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=fff)](https://www.linkedin.com/in/pedro-halmeida/)
[![X](https://img.shields.io/badge/-@rastamansp-000000?style=for-the-badge&logo=x&logoColor=fff)](https://x.com/rastamansp)

---

## ⚡ Filosofia

> Usar a tecnologia e o amor pra mudar o mundo. Um produto no ar de cada vez.
