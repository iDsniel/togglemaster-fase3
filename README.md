# ToggleMaster | Tech Challenge FIAP Fase 4

O projeto instrumenta cinco microsserviços com OpenTelemetry. Prometheus e Grafana apresentam métricas, Loki centraliza logs e Datadog registra traces distribuídos. O Grafana encaminha alertas ao PagerDuty, ao Discord e a um webhook autenticado de recuperação.

A validação no EKS confirmou a sincronização das aplicações no Argo CD, uma avaliação HTTP 200, o evento no DynamoDB e o trace dos cinco serviços. O ensaio de incidente confirmou o disparo da regra, o rollout do serviço de autenticação e o reteste HTTP 200.

A configuração de observabilidade está em `observability/`, a automação em `self-healing/` e a base Terraform em `terraform/`. Consulte o [runbook](docs/phase4-runbook.md) para implantação, validação e recuperação.
