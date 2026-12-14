# Hi, I'm Nguyen Hoai Nhan 👋
### Full-Stack Developer

[![Email](https://img.shields.io/badge/Email-nnguyennhan365%40gmail.com-c14438?style=flat-square&logo=gmail&logoColor=white)](mailto:nnguyennhan365@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-nhnn3106-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nhnn3106)

---

## 📌 About Me

Final-year Software Engineering student at **Industrial University of Ho Chi Minh City (IUH)**, looking for a Full-Stack Developer position. For my capstone I built Vector, a logistics platform with 9 backend services and web and mobile clients. This summer I interned at TMA Solutions on a multi-agent system that automates software testing.

- 🔭 **What I work on:** microservices and event-driven backends, route optimization (VRP), payment flows (escrow, COD), real-time features (WebSocket, WebRTC), LLM agents
- ⚙️ **Main stack:** Java (Spring Boot), TypeScript (NestJS, Next.js, React Native), Python (FastAPI), PostgreSQL, MongoDB, Redis, RabbitMQ, Docker, AWS
- 🎓 **Education:** IUH, Software Engineering, 2022 – March 2027, GPA 3.36/4.0, three-time Academic Merit Scholarship recipient
- 🌐 **English:** TOEIC 800 (Listening & Reading)

---

## 💼 Work Experience

### **AI Agent Developer Intern, TMA Solutions** *(Jul 2026 – Sep 2026)*

**QA AI Agent**: a multi-agent system that automates the testing workflow, from reading project requirements and generating test cases to running tests and writing QA reports.

- Built the Document Analysis Agent with **Google ADK 2.0** and **Gemini** to pull structured business rules and the tech stack out of project documents, with **Pydantic** validation for consistent output.
- Wrote a Strict Validation Checklist (API schemas, test state, UI selectors, UI states, row identifiers) to judge whether a document is ready for automated testing.
- Added a human-in-the-loop step (Loose Mode) where users review AI assumptions, confirm recommendations and give feedback when information is missing.
- Implemented anti-hallucination rules for UI selectors, secure file reading with path traversal protection, multi-turn state injection and LLM token usage logging.
- **Results:** requirement analysis and test spec drafting 60% faster, 95% parsing accuracy on business rules and API schemas, UI selector hallucinations under 5%, 85%+ of suggested test recommendations accepted in review.

**Tech:** Python, Google ADK 2.0, Gemini, Pydantic, YAML, Git

---

## 🚀 Featured Projects

### 1. Vector: Transportation Management System *(Capstone, Jul 2026 – present)*
> Microservices and events | Role: Full-Stack Developer
> 🔗 [Backend](https://github.com/nhnn3106/vector-backend) | [Admin web](https://github.com/nhnn3106/vector-admin-web) | [Driver app](https://github.com/nhnn3106/vector-driver-app)

Businesses place delivery orders on the web, the system groups them and picks vehicles, and drivers deliver through a mobile app.

- **Tech Stack:** Spring Boot, NestJS, FastAPI, OR-Tools, RabbitMQ, Redis, PostgreSQL, Next.js, React Native (Expo), WebRTC, Docker, AWS EC2, GitHub Actions
- **Key Highlights:**
  - **Scale test:** load-tested with **JMeter** at **200 concurrent drivers for 30 minutes**, in line with the figures Ahamove has published. Resizing the Order Service connection pool brought the server error rate down to **0.12%**.
  - **Zero double payouts:** idempotent payment keys and a per-order escrow ledger stop the same COD or escrow payout from running twice. Escrow is held and released per delivery stop, with platform fee rates by driver tier.
  - **Smart dispatch:** designed and built the engine on **OR-Tools VRP** with a local **OSRM** instance. It runs a 3D bin-packing check before assigning a vehicle and widens the driver search radius when nobody is nearby.
  - **Resilient event flow:** connected **9 backend services** (Spring Boot, NestJS, FastAPI) through **RabbitMQ** with dead-letter exchanges, so order, dispatch, payment and notification states move by events and failed messages can be retried.
  - **End-to-end delivery:** built the Next.js 16 business and admin portals and the Expo driver app (live GPS tracking, camera-only delivery photos), plus WebRTC voice calls, WebSocket chat and an LLM assistant that reads Excel/PDF orders and answers financial queries.
  - **Shipped to production:** all 9 services and both clients run on **AWS EC2**, deployed through a GitHub Actions to Docker Hub pipeline.

---

### 2. Riff: Social Media Platform *(Mar 2026 – May 2026)*
> Posts, 24-hour stories and instant messaging | Role: Full-Stack Developer
> 🔗 [Backend](https://github.com/nhnn3106/ott-backend) | [Web](https://github.com/nhnn3106/ott-frontend-web) | [Mobile](https://github.com/nhnn3106/ott-frontend-moblie)

- **Tech Stack:** Spring Boot, Node.js, Express.js, RabbitMQ, Redis, AWS S3, React, React Native
- **Key Highlights:**
  - **30-40% faster feeds:** cut feed loading latency by **30-40%** with **Redis** caching and database indexing.
  - **No lost events:** **RabbitMQ** dead-letter exchanges keep failed Auth and Notification events for retry instead of dropping them.
  - **Event-driven design:** split the backend into 3 microservices (Auth, Media, Notification) that talk through events, for example notifying friends when someone publishes a story.
  - **Media and social features:** built the Media Service for posts and 24-hour stories with files on **AWS S3**, plus friend requests and relationship management through REST APIs.
  - **Solo ownership:** built and deployed the whole system alone, 3 microservices and 2 clients (React web, React Native mobile).

---

### 3. Perfume Shop: E-Commerce Platform *(May 2026)*
> Online store for premium perfume with an admin back office | Role: Full-Stack Developer
> 🔗 [Source code](https://github.com/nhnn3106/shop-perfume) | [Live demo](https://shop-perfume.vercel.app/)

- **Tech Stack:** Java 17, Spring Boot 3, Spring Security, MariaDB, Redis, React 19, TypeScript, Vite, Tailwind CSS, Cloudinary
- **Key Highlights:**
  - **5-10x faster APIs:** cached product lists and categories in **Redis**, which also holds sessions and OTP codes and keeps the store responsive when traffic spikes, for example during flash sales.
  - **Automatic payments:** integrated QR code checkout and instant transaction confirmation through **SePay webhooks**, so orders are confirmed without manual checking.
  - **Secure sign-in:** JWT authentication with Google OAuth2 login, built on Spring Security.
  - **Admin back office:** revenue and order dashboards (Chart.js), real-time inventory control, coupon campaigns, and order/product reports exported to Excel and PDF.
  - **Storefront:** product search and filtering by brand and category, shopping cart, and product reviews. Images are stored and optimized on **Cloudinary**, and the app is deployed on Vercel.

---

## 🛠️ Technical Skills

| Domain | Technologies & Tools |
| :--- | :--- |
| **Languages** | Java, JavaScript, TypeScript, Python |
| **Backend & Frontend** | Spring Boot, NestJS, Node.js, FastAPI, React, Next.js, React Native (Expo), Vite, Tailwind CSS |
| **Data & Messaging** | PostgreSQL, MariaDB, MongoDB, Redis, RabbitMQ |
| **Architecture** | Microservices, event-driven design, WebSockets, WebRTC, Google OR-Tools (VRP), OSRM |
| **Cloud & DevOps** | AWS (EC2, S3), Docker, Nginx, GitHub Actions, JMeter, Git, Postman |
| **AI** | Google ADK, Gemini, Pydantic |
| **Also familiar with** | PHP, Laravel, MS SQL Server, DynamoDB |

---

## 📊 GitHub Activity

<div align="center">
  <a href="https://github.com/nhnn3106">
    <img src="https://streak-stats.demolab.com/?user=nhnn3106&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
  </a>
</div>
