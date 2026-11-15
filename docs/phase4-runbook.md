# Fase 4 | Runbook de observabilidade e recuperação

## Implantação

A configuração usa Argo CD para reconciliar as aplicações no EKS. O gateway OpenTelemetry recebe sinais OTLP. O Prometheus coleta métricas do gateway, o Loki centraliza logs e o Datadog recebe traces. O contexto segue pelas chamadas HTTP e pelos atributos das mensagens SQS.

Antes da implantação, revise o plano Terraform, a capacidade dos nós e o suporte a volumes EBS CSI. Configure os segredos de integração no cluster. Os manifests referenciam os segredos do Grafana, do Collector e do self-healer.

## Validação operacional

1. Confira os nós do EKS e o estado das aplicações no Argo CD.
2. Execute uma avaliação de flag e confirme o evento no DynamoDB.
3. Confira métricas no Prometheus, logs no Loki e o trace distribuído no Datadog.
4. Durante um ensaio controlado, acompanhe a transição do alerta no Grafana e as notificações.

A regra de autenticação avalia uma taxa de HTTP 5xx acima de 5%, com pelo menos 20 requisições em cinco minutos e persistência de dois minutos. O Grafana encaminha alertas ao PagerDuty, ao Discord e ao webhook do self-healer.

## Recuperação controlada

A recuperação fica desativada por padrão. Para um ensaio, habilite a anotação de adesão do auth-service e HEALING_ENABLED no self-healer. O webhook exige autenticação e valida a origem lógica do alerta por seus rótulos. A ação se limita ao deployment auth-service. O SQLite em volume persistente reserva uma tentativa por incidente, com intervalo de 15 minutos entre tentativas.

Confira a anotação de recuperação, o rollout e o reteste HTTP. Ao encerrar o ensaio, desabilite a recuperação e remova a anotação de adesão. Preserve as evidências e confirme o encerramento dos recursos temporários.
