## Syed Aziz — Cloud & DevSecOps Engineer

I work on cloud platforms and the delivery pipelines that run on them: multi-cloud infrastructure (AWS, Azure, GCP), Kubernetes and OpenShift operations, and CI/CD with security controls built in rather than bolted on.

Most of my time goes into the unglamorous parts that decide whether a platform is trustworthy — infrastructure as code that can be reviewed and rolled back, GitOps deployments that match what is actually running, image and code scanning that fails builds before vulnerable artifacts reach a cluster, and monitoring that tells you something is wrong before users do.

- **Platforms:** Kubernetes · OpenShift · Docker · Helm
- **Cloud & IaC:** AWS · Azure · GCP · Terraform
- **Delivery:** ArgoCD (GitOps) · Jenkins · GitLab CI · GitHub Actions
- **Security:** SonarQube · Trivy · SAST and image scanning in pipeline
- **Observability:** Prometheus · Grafana
- **Systems:** Linux · Python · Bash

The delivery pattern I use across projects:

```mermaid
flowchart LR
    A[Commit] --> B[CI: Jenkins / GitLab]
    B --> C[SonarQube gate]
    C --> D[Image build + Trivy scan]
    D -->|pass| E[Registry]
    E --> F[ArgoCD GitOps sync]
    F --> G[Kubernetes / OpenShift]
    G --> H[Prometheus + Grafana]
    D -->|fail| B
```

Selected work is pinned below. Working notes and reference patterns — workload resilience, OpenShift operations, pipeline security gates — are in [platform-engineering-notes](https://github.com/syedaziz10/platform-engineering-notes).

AWS certified.
