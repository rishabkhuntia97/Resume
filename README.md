# Rishab Khuntia — Resume

📄 **[Latest resume (PDF)](Rishab_Khuntia_Resume_Updated.pdf)**

## Summary

Software engineer with 5+ years of experience building distributed backend systems, payment infrastructure, and full-stack applications, now applying that background to LLM and RAG systems. Currently at **American Express**, owning the migration of an end-of-life payment authorization platform to NGINX that carries **100M+ transactions per month** for hundreds of thousands of merchants. M.S. in Computer Science (AI and Cloud Computing) from the University of Texas at Arlington.

## Experience

- **Software Engineer, American Express** (04/2026 – Present, Scottsdale, AZ)
  - Leading migration of 12 authorization URLs to NGINX; 6 of 12 migrated so far, with staged cutovers across 6 data centers and migration errors kept below 5%.
  - Built NGINX proxy configs with mutual TLS (certificates managed in HashiCorp Vault) and Go routing logic driven by Consul rules.
  - On-call for NGINX, Envoy, Web Proxy and Core Router; led F5 / TLS debugging and expanded BDD coverage to ~16,000 test cases.
- **Software Developer IV, Paycom** (01/2024 – 02/2026, Grapevine, TX)
  - Built Kafka-based Spring Boot microservices with ordered, idempotent event processing.
  - Built a Vert.x CRM integration pipeline with Adobe marketing APIs, including CCPA/GDPR consent handling.
  - Improved search latency for a CRM used by 2M users; built React geofencing and territory-mapping tools.
- **Software Development Intern, Paycom** (05/2023 – 08/2023): Java cookie-lifecycle microservice that cut page load times by 50%; React caching work that made data-heavy tables 40% faster.
- **Full Stack Developer, Cognizant** (08/2020 – 11/2021, Chennai): large-scale data comparison service for a banking client; 75% reduction in customer-reported issues.
- **Programmer Intern, Cognizant** (01/2020 – 05/2020, Pune): AWS-hosted e-commerce site at 99.9% uptime.

## Projects

- **[PayDocs Copilot](https://github.com/rishabkhuntia97/PayDocs-Copilot)**: a RAG assistant over Stripe docs (Python, LangChain, Gemini on Vertex AI, Qdrant). Built a 50-question evaluation set; raised Hit@4 from 65% to 84% with heading-aware chunking and hybrid search with Reciprocal Rank Fusion, and raised faithfulness from 82% to 93%.
- **AI-Built Expense-Sharing App**: used the REA MCP server and AI coding agents to analyze and rebuild an expense-sharing app, with Claude-powered receipt scanning.

## Skills

**Languages:** Java, Go, Python, JavaScript, TypeScript, SQL
**Backend & distributed systems:** Spring Boot, Vert.x, Kafka, gRPC, REST, SOAP, microservices
**Infrastructure:** NGINX, Envoy, Consul, mTLS, HashiCorp Vault, F5, Kubernetes, Docker, Azure, AWS
**Observability:** Splunk, Kibana, Grafana, Azure App Insights
**AI / ML:** LLMs, RAG, MCP, AI agents, TensorFlow, PyTorch

## Education & Certifications

- M.S. Computer Science, University of Texas at Arlington (2022–2023), GPA 3.7, Maverick Advantage Distinction
- Microsoft Certified: Azure Fundamentals (AZ-900)
- Google Cloud: Prompt Design in Vertex AI Skill Badge
