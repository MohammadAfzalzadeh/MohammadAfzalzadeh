<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/MohammadAfzalzadeh/MohammadAfzalzadeh/main/assets/platform-header-mobile.svg" />
    <img src="./assets/platform-header.svg" width="960" alt="Mohammad Afzalzadeh, DevOps / DataOps Engineer. A PostgreSQL diagram shows replication and archived WAL feeding point-in-time recovery." />
  </picture>
</p>

I build Kubernetes environments for PostgreSQL and test what happens when they fail. My public labs cover provisioning, replication, observability, and recovering data to a known point in time.

<p>
  <a href="#selected-projects">Selected projects</a> ·
  <a href="#lab-notes">Lab notes</a> ·
  <a href="#toolkit">Toolkit</a> ·
  <a href="https://github.com/MohammadAfzalzadeh?tab=overview">GitHub activity</a>
</p>

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/dbaas/tree/feat/dbaas-platform-review"><img src="./assets/postgres-dbaas.svg" width="460" alt="PostgreSQL DBaaS" /></a>
      <p>Provision PostgreSQL through Helm and exercise failover, backup, and isolated recovery with Patroni, PgCat, WAL-G, and MinIO.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/selectiveRecovery"><img src="./assets/selective-recovery.svg" width="460" alt="Selective Recovery" /></a>
      <p>Restore to a point before a data incident with CloudNativePG, then use Loki logs to select which queries to replay.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/pawprint-kubernetes"><img src="./assets/pawprint.svg" width="460" alt="PawPrint on Kubernetes" /></a>
      <p>Test rolling updates, workload failures, and database recovery on Kind with a PostgreSQL standby serving read-only reports.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MohammadAfzalzadeh/ElasticSearch-Kibana-sample-project"><img src="./assets/search-analytics.svg" width="460" alt="Search &amp; Analytics" /></a>
      <p>Prepare and index IEEE article data with Python and Elasticsearch, then explore and visualize it in Kibana.</p>
    </td>
  </tr>
</table>

## Lab notes

- **Can data survive after a restore?** [DBaaS isolated recovery and durability evidence](https://github.com/MohammadAfzalzadeh/dbaas/blob/feat/dbaas-platform-review/docs/evidence/README.md)
- **What happens when a pod or worker disappears?** [PawPrint failure testing](https://github.com/MohammadAfzalzadeh/pawprint-kubernetes/blob/main/docs/failure-testing.md)
- **How do you cut over to a recovered database and roll back?** [PawPrint recovery acceptance report](https://github.com/MohammadAfzalzadeh/pawprint-kubernetes/blob/main/docs/live-recovery-acceptance-report.md)

## Toolkit

| Area | Tools |
| --- | --- |
| **Platform & delivery** | Kubernetes · Helm · Docker · Ansible / Kubespray · GitHub Actions |
| **Data operations** | PostgreSQL · Patroni · CloudNativePG · PgCat · WAL-G · MinIO |
| **Observability & search** | Prometheus · Grafana · Loki · Elasticsearch · Kibana |
