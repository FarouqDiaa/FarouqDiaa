<h1 align="center">Farouq Diaa Eldin</h1>

<p align="center">
  <b>Software Engineer · Backend, Cloud & Applied AI</b><br>
  Cairo, Egypt · B.Sc. Computer Engineering, Cairo University
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/farouq-diaa-eldin-9b8063251"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:farouqdiaaeldin@gmail.com"><img src="https://img.shields.io/badge/Email-farouqdiaaeldin%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build backend services, production AI applications and the cloud infrastructure they run on, mostly in .NET and Python on AWS and Azure.

---

### Experience

- **Software Engineer**, Link Datacenter (LDC)
- **Full-Stack Engineer**, Smartec for Digital Systems · *client: IndustrAI*
- **Software Engineering Intern**, Iotblue · Spain

---

### Core projects

**Multi-tenant AI assistant**: a conversational assistant on AWS that answers plain-language questions about customers' documents, spreadsheets and live operational data.
- Designed a question-routing pipeline on Amazon Bedrock that combines RAG, natural-language-to-SQL and agents, and falls back automatically when a single pass misses.
- Built the serverless Python backend and the React/TypeScript frontend, including async handling for long-running answers, source citations and charts.
- Wrote the infrastructure as code in Terraform, with per-tenant deployments, approval-gated environments and per-request cost tracking.
- Brought the platform into compliance with an AWS Well-Architected Framework Review (WAFR).

**Billing reconciliation platform**: .NET background services that collect infrastructure and CRM data into a central store, and a reconciliation engine that compares what each customer runs with what they are billed for.

**Single sign-on service**: a multi-tenant identity provider serving 70+ tenants.

**Email integration API**: a Clean Architecture .NET service that sends and tracks email conversations for automated workflows, with a durable outbox, webhook-based updates and rate limiting.

**Also:** built high-performance search indexing for a website with 30M+ users, and led the software team behind an online registration system that 10,000+ students signed up through.

---

### Featured project: C-Outing

C-Outing is a venue discovery and recommendation platform for Cairo, covering 7,000+ venues. I designed and built the whole backend:
- **Architecture and infrastructure:** system design, APIs and deployment.
- **Hybrid search engine:** merges full-text database search, live Google Maps scraping and a Neo4j graph-based recommendation service into one ranked list.
- **Retrieval:** Lucene for text search and FAISS (IVF+PQ, HNSW) for vector similarity.

---

### Tech stack

| Area | Tools |
|---|---|
| **Backend** | C# / .NET, Entity Framework, Python, Go, Node.js, REST APIs, Clean Architecture |
| **AI / LLM** | Amazon Bedrock, RAG, NL-to-SQL, pgvector, FAISS |
| **Cloud** | AWS (Lambda, API Gateway, DynamoDB, Aurora, S3, Cognito, SQS) · Azure |
| **Infrastructure and CI/CD** | Terraform, Azure DevOps Pipelines, Docker, Kubernetes |
| **Identity** | OAuth 2.0 / OIDC, SSO, JWT / JWE |
| **Data and search** | SQL Server, PostgreSQL, MySQL, MongoDB, DynamoDB, Neo4j, Lucene |
| **Frontend** | React, TypeScript, Angular |
| **Other languages** | C, C++, Java, VHDL |

**Certifications:** AWS Certified Cloud Practitioner · Huawei Cloud Certified Developer

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=FarouqDiaa&layout=compact&theme=dracula&hide_border=true" />
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=FarouqDiaa&layout=compact&theme=default&hide_border=true" alt="Top languages" />
  </picture>
</div>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=FarouqDiaa&style=flat-square&color=blue" alt="Profile views" />
</div>
