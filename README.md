<h1 align="center">Hi, I'm Shubhankar Das</h1>
<h3 align="center">Java Backend Engineer · Distributed Systems · Generative AI</h3>
<p align="center">I build the services behind sign-ins, financial workflows and real-time notifications.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shubhankardas77395"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge"></a>
  <a href="mailto:shubhankardas.kgec@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://leetcode.com/shubhankar-bt/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=white"></a>
</p>

## About me

I'm a **Backend Engineer at Tata Consultancy Services (TCS)**. Since August 2024, I've worked on enterprise financial software, from designing APIs and reviewing code to tuning database queries and supporting production releases.

I'm exploring **Spring AI** for AI-powered Java applications. My current design challenge is helping job seekers find changes in Bengali and English recruitment notices and verify them against the original PDFs.

🎓 **Kalyani Government Engineering College** · B.Tech in Information Technology · 2020–2024

## Technology stack

<p align="center">
<img alt="Java" src="https://img.shields.io/badge/Java_17%2F21-ED8B00?style=flat-square">
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
<img alt="Exploring Spring AI" src="https://img.shields.io/badge/Exploring-Spring_AI-6D56B3?style=flat-square&logo=spring&logoColor=white">
<img alt="Kafka" src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

## Selected projects & research

<table>
<tr>
<td width="50%" valign="top">
<sub>FULL-STACK ENGINEERING</sub>
<h3><a href="https://github.com/shubhankar-bt/jns-study">JNS Study Bangla</a></h3>
<p>A Bengali and English learning platform for exam aspirants. I built the publishing workflow, role-based access and a searchable PDF library.</p>
<p><strong>Java 21 · Spring Boot · PostgreSQL · Next.js</strong></p>
<a href="https://github.com/shubhankar-bt/jns-study#architecture">Explore the architecture →</a>
</td>
<td width="50%" valign="top">
<sub>GENERATIVE AI IN JAVA · DESIGN IN PROGRESS</sub>
<h3>Recruitment Intelligence</h3>
<p>What changed between two versions of a job notice? I’m designing a JNS Study feature that pairs each revised deadline with the passage that explains it.</p>
<p><strong>Spring AI · Gemini · pgvector</strong></p>
<a href="#how-id-verify-a-deadline-change">See the proposed workflow →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>MOBILE ANALYTICS</sub>
<h3><a href="https://github.com/shubhankar-bt/FinGenieNxt">FinGenie</a></h3>
<p>An expense tracker that turns daily purchases into category charts. Users can record spending and see where their money goes.</p>
<p><strong>Kotlin · Jetpack Compose · MVVM · Firebase</strong></p>
<a href="https://github.com/shubhankar-bt/FinGenieNxt#-screenshots">View the dashboard →</a>
</td>
<td width="50%" valign="top">
<sub>ALGORITHMS IN JAVA</sub>
<h3><a href="https://github.com/shubhankar-bt/DSA">DSA</a></h3>
<p>My problem-solving notebook starts with clues in the question. Each topic connects a pattern to Java implementations and revision prompts.</p>
<p><strong>Java · Graphs · Trees · Binary search</strong></p>
<a href="https://github.com/shubhankar-bt/DSA/tree/main/Graphs">Open the graph guide →</a>
</td>
</tr>
</table>

## Engineering notes

### Five requests, one session

When several browser tabs try to refresh a session at once, they can all present the same token. In **JNS Study Bangla**, I used a database transaction to ensure that only one request could exchange that token.

| Concurrent requests | Successful refresh | Rejected reuses | Profile after refresh |
| :---: | :---: | :---: | :---: |
| **5** | **1** × HTTP 200 | **4** × HTTP 401 | **HTTP 200** |

The last check mattered. It confirmed that the successful request still had a working session after the other four were rejected in the local test.

[Follow the authentication sequence →](https://github.com/shubhankar-bt/jns-study#session-lifecycle)

### How I'd verify a deadline change

A recruitment notice can contain an exam date, a payment deadline and an application deadline. A useful answer needs to distinguish all three.

| Step | Proposed implementation |
| --- | --- |
| **Find the evidence** | Use OCR for scanned pages and combine keyword search with pgvector embeddings to retrieve matching passages from both notices. |
| **Extract the change** | Use Spring AI with Gemini to map each passage to a Java record containing the event, date, page and supporting text. |
| **Check before publishing** | Compare dates for the same event in Java. Send conflicting or missing evidence to a reviewer and show the original pages alongside the proposed change. |

**First test I'd run** — If only the exam date moves, the application deadline should stay unchanged.

[Explore the JNS Study roadmap →](https://github.com/shubhankar-bt/jns-study#planned-recruitment-intelligence-extension)

<details>
<summary><strong>More about my engineering toolkit</strong></summary>

| Area | Tools and techniques |
| --- | --- |
| Backend | Java 17/21, Spring Boot, WebFlux, REST, JDBC, Resilience4j |
| Security | Spring Security, JWT, JWE, LDAP, MFA, role-based access control |
| Event processing | Apache Kafka, Kafka Connect, Debezium, Redis |
| Data | SQL, PostgreSQL, Oracle, Apache Druid, HDFS |
| Applied AI | LangChain4j, Llama 3.1, RAG, embeddings, Redis vector search |
| Deployment and monitoring | Docker, Kubernetes, NGINX, Actuator, Prometheus, Grafana |
| Web and mobile | TypeScript, Next.js, React, Kotlin, Jetpack Compose, Firebase |

</details>

## GitHub activity

<p align="center">
  <img width="44%" alt="Public GitHub statistics" src="./assets/github-stats.svg">
  <img width="52%" alt="GitHub contribution streak" src="https://streak-stats.demolab.com/?user=shubhankar-bt&amp;hide_border=true&amp;theme=transparent">
</p>

---

<p align="center"><strong>Building Java services or exploring applied AI?</strong><br>
<a href="https://www.linkedin.com/in/shubhankardas77395">Connect on LinkedIn</a> · <a href="mailto:shubhankardas.kgec@gmail.com">Send me an email</a></p>
