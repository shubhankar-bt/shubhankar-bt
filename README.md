<h1 align="center">Shubhankar Das</h1>
<p align="center"><strong>Java Backend Engineer · Distributed Systems · Applied AI</strong></p>
<p align="center">
  <a href="https://www.linkedin.com/in/shubhankardas77395">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:shubhankardas.kgec@gmail.com">Email me</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/shubhankar-bt/">LeetCode</a>
</p>

I build backend services for financial software at **Tata Consultancy Services**. My work spans authentication, event processing and database performance. I also help plan backend work, review code and guide releases into production.

## Selected public repositories

| Project | What I built | Explore |
| --- | --- | --- |
| **[JNS Study Bangla](https://github.com/shubhankar-bt/jns-study)** | A bilingual education platform where students can search Bengali and English articles, download PDFs and save reading lists. Built with Java 21, Spring Boot, PostgreSQL and Next.js. | [Architecture](https://github.com/shubhankar-bt/jns-study#architecture) |
| **[1TapDOCs](https://github.com/shubhankar-bt/1TapDOCs)** | An Android app for organizing academic records, government documents and PDFs so they're easy to find on a phone. | [App screens](https://github.com/shubhankar-bt/1TapDOCs#getting-started) |
| **[FinGenie](https://github.com/shubhankar-bt/FinGenieNxt)** | A Kotlin and Jetpack Compose expense tracker that turns daily entries into spending charts by category. | [Screenshots](https://github.com/shubhankar-bt/FinGenieNxt#-screenshots) |
| **[DSA](https://github.com/shubhankar-bt/DSA)** | A Java algorithms notebook organized around clues in a problem statement, with worked solutions and prompts for revision. | [Graph guide](https://github.com/shubhankar-bt/DSA/tree/main/Graphs) |

## One engineering problem I enjoyed

**What happens when five requests try to refresh the same session at once?**

In JNS Study Bangla, I tied refresh-token rotation to a database transaction so only one request could exchange the old token. In a local concurrency test, **one request succeeded and four returned HTTP 401**. I then verified that the winning session could still load the user's profile.

[Follow the session lifecycle →](https://github.com/shubhankar-bt/jns-study#session-lifecycle)

## Tools I work with

| Area | Technologies |
| --- | --- |
| Backend & security | Java 17/21, Spring Boot, WebFlux, Spring Security, REST, JWT, LDAP, RBAC |
| Events & data | Kafka, Debezium, Redis, PostgreSQL, Oracle, JDBC, Apache Druid |
| Deployment & monitoring | Docker, Kubernetes, NGINX, Resilience4j, Prometheus, Grafana |
| AI & retrieval | LangChain4j, Llama 3.1, embeddings, Redis vector search |
| Web & mobile | TypeScript, React, Next.js, Kotlin, Jetpack Compose, Firebase |

**What I'm exploring next** · How can a job seeker tell when an official notice changes an application deadline? I'm designing a Bengali and English document workflow for JNS Study Bangla that links each change to its source for human review. The planned stack includes OCR, Spring AI, Gemini and pgvector.

---

**Education** · B.Tech in Information Technology, Kalyani Government Engineering College, 2024

<details>
<summary>GitHub activity</summary>

![GitHub activity summary](./assets/github-stats.svg)

</details>
