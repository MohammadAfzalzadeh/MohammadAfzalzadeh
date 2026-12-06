<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/platform-header-mobile.svg" />
    <img src="./assets/platform-header.svg" width="960" alt="Mohammad Afzalzadeh — Platform / Database Reliability Engineer. PostgreSQL streams WAL to a standby and archives it for point-in-time recovery." />
  </picture>
</p>

<p>
  <a href="#featured-projects">Featured projects</a> ·
  <a href="#engineering-notes">Engineering notes</a> ·
  <a href="#engineering-journey">Engineering journey</a>
</p>

## About

I build backend services and Kubernetes environments and test how they behave under failure. I’m particularly interested in what happens to a workload when a component disappears, how to recover PostgreSQL to a consistent state, and which signals help explain what went wrong. In my database labs, I test restores and rollbacks to see whether the recovery plan works in practice.

## Engineering focus

| Area | What I work on |
| --- | --- |
| **Database engineering** | PostgreSQL provisioning, replication, WAL, backup and point-in-time recovery |
| **Platform engineering** | Kubernetes workloads, Helm packaging, containers and infrastructure automation |
| **Reliability engineering** | Failover, rollback, failure drills and recovery validation |
| **Observability** | Metrics, logs and search with Prometheus, Grafana, Loki, Elasticsearch and Kibana |

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/dbaas"><img src="./assets/postgres-dbaas.svg" width="460" alt="DBaaS — Helm provisions a Patroni-managed PostgreSQL cluster" /></a>
      <p>Provision PostgreSQL through Helm and test primary failure. Patroni coordinates failover, PgCat handles connections, and WAL-G archives backups and WAL to MinIO.</p>
      <p><a href="https://github.com/MohammadAfzalzadeh/dbaas">DBaaS</a> · <a href="https://github.com/MohammadAfzalzadeh/dbaas/tree/feat/dbaas-platform-review/docs/evidence">Recovery evidence</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/selectiveRecovery"><img src="./assets/selective-recovery.svg" width="460" alt="Selective Recovery — restore, filter, and replay" /></a>
      <p>Recover from a bad write by restoring a separate PostgreSQL cluster with CloudNativePG and WAL archived in MinIO, then use Loki logs to select healthy queries for replay.</p>
      <p><a href="https://github.com/MohammadAfzalzadeh/selectiveRecovery">Selective Recovery</a> · <a href="https://github.com/MohammadAfzalzadeh/selectiveRecovery/blob/master/readme.md">Recovery runbook</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/pawprint-kubernetes"><img src="./assets/pawprint.svg" width="460" alt="PawPrint Kubernetes — application and reporting paths through PostgreSQL" /></a>
      <p>Test rollout, rollback and recovery on Kind. PetClinic writes to the PostgreSQL primary, reports read from the standby, and Prometheus and Grafana expose signals during failure drills.</p>
      <p><a href="https://github.com/MohammadAfzalzadeh/pawprint-kubernetes">PawPrint Kubernetes</a> · <a href="https://github.com/MohammadAfzalzadeh/pawprint-kubernetes/blob/main/docs/acceptance-report.md">Acceptance report</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/doctoryar"><img src="./assets/doctoryar.svg" width="460" alt="DoctorYar — Next.js client, FastAPI service, and PostgreSQL" /></a>
      <p>Keep a Persian directory and booking MVP deployable with a modular FastAPI backend, a Next.js web app, PostgreSQL and Redis. GitHub Actions runs tests and security scans.</p>
      <p><a href="https://github.com/MohammadAfzalzadeh/doctoryar">DoctorYar</a> · <a href="https://github.com/MohammadAfzalzadeh/doctoryar/pull/1">DevSecOps changes</a> <em>(GitHub access required)</em></p>
    </td>
  </tr>
</table>

Other work · [Elasticsearch & Kibana](https://github.com/MohammadAfzalzadeh/ElasticSearch-Kibana-sample-project) · [NestJS Task Management](https://github.com/MohammadAfzalzadeh/nest-task-management) · [Linux Shell](https://github.com/Soroush-Pasandideh/OS_Linux_Shell)

## Engineering Notes

- **PostgreSQL durability** — [DBaaS recovery evidence](https://github.com/MohammadAfzalzadeh/dbaas/blob/feat/dbaas-platform-review/docs/evidence/README.md) records isolated restore and checks that recovered data survives a restart. The [project status](https://github.com/MohammadAfzalzadeh/dbaas/blob/feat/dbaas-platform-review/docs/evidence/project-status.md) records the limits of the lab.
- **Kubernetes failure drills** — [PawPrint failure testing](https://github.com/MohammadAfzalzadeh/pawprint-kubernetes/blob/main/docs/failure-testing.md) describes the checks used after deleting a pod or losing a worker.
- **Cutover and rollback** — [PawPrint live recovery acceptance report](https://github.com/MohammadAfzalzadeh/pawprint-kubernetes/blob/main/docs/live-recovery-acceptance-report.md) documents a recovery rehearsal with old and restored database instances kept separate during verification.

## Technical stack

| Domain | Tools |
| --- | --- |
| <img src="./assets/stack-backend.svg" width="18" height="18" alt="" /> **Backend** | Java · Node.js · NestJS · Python · FastAPI · C# |
| <img src="./assets/stack-databases.svg" width="18" height="18" alt="" /> **Databases** | PostgreSQL · MySQL · Redis · SQL Server |
| <img src="./assets/stack-infrastructure.svg" width="18" height="18" alt="" /> **Infrastructure** | Kubernetes · Docker · Helm · Ansible · Kubespray |
| <img src="./assets/stack-reliability.svg" width="18" height="18" alt="" /> **Database reliability** | Patroni · CloudNativePG · WAL-G · PgCat · MinIO |
| <img src="./assets/stack-observability.svg" width="18" height="18" alt="" /> **Observability** | Prometheus · Grafana · Loki · Elasticsearch · Kibana |
| <img src="./assets/stack-delivery.svg" width="18" height="18" alt="" /> **Delivery** | GitHub Actions · CI/CD · DevSecOps |

## Engineering journey

- **2020–2022** — Java and C# applications, mobile APIs, SQL-backed projects, and a Linux shell.
- **2023–2024** — Backend APIs, Redis and service tests, followed by Elasticsearch indexing and compiler analysis.
- **2025** — A NestJS task-management backend, a networked ESP32 project, and the first PostgreSQL DBaaS experiments on Kubernetes.
- **2026** — Selective recovery, backup validation, Kubernetes failure drills, and observability.

## Activity & contact

[GitHub contribution activity](https://github.com/MohammadAfzalzadeh#js-contribution-activity) · [Public repositories](https://github.com/MohammadAfzalzadeh?tab=repositories) · [GitHub profile](https://github.com/MohammadAfzalzadeh)
