<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-console-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-console-light.svg" />
  <img alt="Peeraphat Phuthong — DevOps, Cloud Infrastructure & Software Engineer Console" src="./assets/hero-console-dark.svg" width="100%" />
</picture>

<p align="left">
  <code>&gt; connect:</code>&nbsp;
  <a href="https://peeraphatphuthong.github.io"><strong>peeraphatphuthong.github.io</strong></a>
  &nbsp;<code>|</code>&nbsp;
  <a href="mailto:peeraphat.phuthong@gmail.com"><strong>peeraphat.phuthong@gmail.com</strong></a>
  &nbsp;<code>|</code>&nbsp;
  <a href="https://www.linkedin.com/in/peeraphat-phuthong-018927430/"><strong>linkedin</strong></a>
  &nbsp;<code>|</code>&nbsp;
  <code>Bangkok, TH</code>
</p>

---

### `// 01` · Delivery Architecture

Digital Technology &amp; IT graduate (**GPAX 3.91**) focused on reliable infrastructure, automated delivery, and clean backend systems. Experienced operating **20+ production web services**, **Kubernetes (GKE &amp; RKE2)** clusters, **Terraform AWS** stacks, multi-node **NGINX** load balancers, and **Java Spring Boot** services.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-flow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-flow-light.svg" />
  <img alt="Production Delivery Blueprint — Build, Verify, Provision, Deliver, Observe" src="./assets/architecture-flow-dark.svg" width="100%" />
</picture>

---

### `// 02` · Selected Systems &amp; Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/peeraphatphuthong/AWS_Workshop">AWS_Workshop</a></strong>
      &nbsp;<code>IaC</code> <code>AWS</code> <code>FinOps</code><br />
      <sub>Retail Store Health Platform on AWS with Terraform</sub>
      <br /><br />
      <ul>
        <li>Modular Terraform (<code>network</code>, <code>database</code>, <code>web</code>, <code>observability</code>, <code>fargate</code>) with separate <code>dev</code> / <code>prod</code> roots.</li>
        <li>2-AZ VPC, ALB + Auto Scaling Group &amp; ECS Fargate (Spot), private RDS MySQL 8.4 (TLS + Secrets Manager), zero-SSH via SSM.</li>
        <li>GitHub Actions CI/CD with <strong>TFLint</strong> &amp; <strong>Trivy</strong>, CloudWatch + SNS alerts, and EventBridge off-hours FinOps scheduling.</li>
      </ul>
      <sub><code>Terraform</code> · <code>AWS</code> · <code>ECS Fargate</code> · <code>RDS MySQL</code> · <code>NGINX</code> · <code>Node.js</code> · <code>GitHub Actions</code></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/peeraphatphuthong/it-infra-docker-stack">it-infra-docker-stack</a></strong>
      &nbsp;<code>Docker</code> <code>Security</code> <code>CI</code><br />
      <sub>Production-Oriented Multi-Container Web Infrastructure</sub>
      <br /><br />
      <ul>
        <li>Segmented 4-tier Docker Compose stack: <strong>Nginx 1.27</strong> reverse proxy, <strong>React 18</strong> SPA, <strong>Django 4.2 LTS</strong> (Gunicorn), and <strong>PostgreSQL 15.2</strong>.</li>
        <li>Zero-exposure DB on an isolated internal-only network (<code>backend_net</code>), non-root multi-stage images, and healthcheck startup ordering.</li>
        <li>Hardened Nginx (rate limiting, security headers, gzip) with automated GitHub Actions stack verification CI.</li>
      </ul>
      <sub><code>Docker Compose</code> · <code>Nginx</code> · <code>React</code> · <code>Django</code> · <code>Gunicorn</code> · <code>PostgreSQL</code> · <code>GitHub Actions</code></sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong><a href="https://github.com/peeraphatphuthong/namjai-water-platform">namjai-water-platform</a></strong>
      &nbsp;<code>Spring Boot 3</code> <code>React Native</code> <code>PostgreSQL</code> <code>CI/CD</code><br />
      <sub>Production-Grade Community Water Utility Mobile App &amp; Billing Platform</sub>
      <br /><br />
      <ul>
        <li>Monorepo refactoring a legacy utility project into a production-ready <strong>Java 17 / Spring Boot 3.3</strong> API (<strong>PostgreSQL 16</strong> + <strong>Flyway</strong> migrations) and a 4-role <strong>Expo React Native (TypeScript)</strong> mobile app (Member, Officer, Head Officer, Technician).</li>
        <li>Hardened stateless <strong>JWT + rotating refresh tokens</strong>, BCrypt password hashing, <code>@PreAuthorize</code> RBAC, single-use OTP recovery, server-side <code>BigDecimal</code> tiered tariff calculation, and idempotent daily overdue penalty scheduling (<code>Asia/Bangkok</code>).</li>
        <li>Non-root multi-stage <strong>Docker</strong> containerization, RFC 7807 error handling, OpenAPI/Swagger, Actuator health checks, and <strong>GitHub Actions CI</strong> running JUnit 5/Testcontainers integration tests, <strong>Trivy</strong> container scans, TypeScript, ESLint, and Jest.</li>
      </ul>
      <sub><code>Java 17</code> · <code>Spring Boot 3</code> · <code>PostgreSQL 16</code> · <code>Flyway</code> · <code>React Native (Expo)</code> · <code>TypeScript</code> · <code>Docker</code> · <code>GitHub Actions</code> · <code>Trivy</code></sub>
    </td>
  </tr>
</table>

---

### `// 03` · Production Experience

> **`2026.04 – 2026.08`** &nbsp;·&nbsp; **DevOps Engineer** — *Electronics Extreme*
> - Automated **GitHub Actions** CI/CD pipelines across staging and production for **20+ web services** (Static, Next.js, Laravel).
> - Operated a multi-node **NGINX** load-balancer fleet across 4 environments enabling zero-downtime rolling production releases.
> - Operated **GCP (Cloud Run, Cloud SQL)**; resolved a production DB connection-pool exhaustion outage via Cloud SQL right-sizing and Cloud Run concurrency tuning.
> - Automated DNS provisioning (**Cloudflare API**) and wildcard TLS certificate lifecycle (**Certbot**); debugged cross-stack Docker, Redis/RDS, and VPC incidents.

> **`2025.06 – 2026.02`** &nbsp;·&nbsp; **DevOps Engineer Intern** — *SKY ICT Public Company Limited*
> - Provisioned and managed **Kubernetes** clusters on **GKE** and on-premise **RKE2** using declarative YAML, **ArgoCD (GitOps)**, and **Helm**.
> - Built CI/CD pipelines as code with **Jenkins** + **SonarQube** automated quality gates and configured **NGINX Ingress** traffic routing.
> - Deployed end-to-end observability (**Prometheus, Grafana, Loki, ELK Stack**), container vulnerability scanning (**Trivy** + custom Grafana security dashboards), and cluster-wide SSO (**Keycloak + OAuth2-Proxy**).

> **`2024.01 – 2024.05`** &nbsp;·&nbsp; **Software Engineer Intern (Gosoft Rookie Program)** — *Gosoft (Thailand) Co., Ltd.*
> - Led refactoring migrating legacy Java applications to **Java Spring Boot**, improving modularity and enterprise engineering alignment.
> - Developed, tested, and delivered components with IntelliJ IDEA, SourceTree, AWS, Postman, and Jaspersoft.

---

### `// 04` · Technical Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-matrix-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/stack-matrix-light.svg" />
  <img alt="Technical Stack Matrix — Cloud, CI/CD, Networking, Observability, Backend, Frontend and Databases" src="./assets/stack-matrix-dark.svg" width="100%" />
</picture>

---

### `// 05` · Education &amp; Credentials

```text
2022–2026  B.Sc. Digital Technology & Information Technology   Panyapiwat Institute of Management (GPAX 3.91)
2026       DevOps Engineer Intern Certificate                  SKY ICT Public Company Limited
2024       Gosoft Rookie Program — Certificate                 Gosoft Academy
2023       Information Technology Passport Examination (IP)    ITPEC & NSTDA
```

---

<sub><code>$ uptime</code> — building resilient infrastructure &amp; clean software in Bangkok, Thailand.</sub>
