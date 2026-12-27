## Syed Aziz — Cloud & DevSecOps Engineer

I am based in Riyadh and work on cloud platforms and the pipelines that deliver to them — mainly Kubernetes and OpenShift, with Terraform for infrastructure and security checks built into CI/CD rather than added at the end.

Most of the work is unglamorous and that is the point: deployments that can be rolled back, resource limits and probes set before a workload reaches a shared cluster, image scans that actually block a release, and alerts that tell you what broke instead of just that something did.

- **Platforms:** Kubernetes · OpenShift · Docker · Helm
- **Cloud and IaC:** AWS · Azure · GCP · Terraform
- **Delivery and security:** ArgoCD · Jenkins · GitLab CI · GitHub Actions · SonarQube · Trivy
- **Observability and systems:** Prometheus · Grafana · Linux · Python · Bash

The delivery flow I tend to use: commit → CI build and tests → SonarQube quality gate → image build and Trivy scan → registry → ArgoCD sync to Kubernetes/OpenShift → Prometheus and Grafana watching the result. A failed gate stops the release; it does not get waved through.

### Selected work

- [platform-engineering-notes](https://github.com/syedaziz10/platform-engineering-notes) — reference patterns I keep for Kubernetes/OpenShift operations: workload resilience, resource and probe settings, OpenShift-specific differences, and where SonarQube and Trivy gates belong in a pipeline.
- [tier2-helm-app](https://github.com/syedaziz10/tier2-helm-app) — an application and database deployed to Kubernetes with Helm, delivered through a Jenkins pipeline with Trivy image scanning and Prometheus alerting rules.

AWS certified. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/syedclouddevops).
