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

I like working on questions that surface under load. How should a login service respond when a dependency slows down? How can a batch job process more records without holding the entire dataset in memory?

🎓 **Kalyani Government Engineering College** · B.Tech in Information Technology · 2020–2024

## Technology stack

<p align="center">
<img alt="Java" src="https://img.shields.io/badge/Java_17%2F21-ED8B00?style=flat-square">
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
<img alt="Kafka" src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

## Selected public repositories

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
<sub>ANDROID DEVELOPMENT</sub>
<h3><a href="https://github.com/shubhankar-bt/1TapDOCs">1TapDOCs</a></h3>
<p>I built this app so students could open academic records and personal documents from their phones without keeping every PDF on the device.</p>
<p><strong>Android · Document management</strong></p>
<a href="https://github.com/shubhankar-bt/1TapDOCs#getting-started">See the app screens →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>MOBILE ANALYTICS</sub>
<h3><a href="https://github.com/shubhankar-bt/FinGenieNxt">FinGenie</a></h3>
<p>An expense tracker that turns daily purchases into category charts. Users can record spending and see where their money goes.</p>
<p><strong>Kotlin · Jetpack Compose · Firebase</strong></p>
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

### What I'm exploring in applied AI

How can a job seeker spot a revised application deadline buried in a Bengali or English recruitment notice? I'm designing a workflow that compares notices, highlights changes and shows a reviewer the original passage. I'm evaluating **Spring AI, Gemini and pgvector** for extraction and retrieval.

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

<p align="center"><strong>Working on a Java backend or a distributed systems problem?</strong><br>
<a href="https://www.linkedin.com/in/shubhankardas77395">Connect on LinkedIn</a> · <a href="mailto:shubhankardas.kgec@gmail.com">Send me an email</a></p>
