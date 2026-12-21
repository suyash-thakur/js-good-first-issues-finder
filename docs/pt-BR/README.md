# Templates Quantangle

[Deutsch](../de/README.md) | [English](../../README.md)

[![Validate templates](https://github.com/Quant-angle-ai/templates/actions/workflows/validate.yml/badge.svg)](https://github.com/Quant-angle-ai/templates/actions/workflows/validate.yml)
[![License: Quantangle Source-Available](https://img.shields.io/badge/license-source--available-blue.svg)](../../LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Good first issues](https://img.shields.io/github/issues/Quant-angle-ai/templates/good%20first%20issue?label=good%20first%20issues&color=7057ff)](https://github.com/Quant-angle-ai/templates/labels/good%20first%20issue)
[![Discussions](https://img.shields.io/badge/discussions-join-blue)](https://github.com/Quant-angle-ai/templates/discussions)

Modelos de diagramas abertos e reutilizáveis para o [Quantangle](https://quantangle.ai). Cada modelo é um pequeno arquivo JSON: camadas de componentes mais os fluxos entre eles. Abra um no Quantangle e ele se torna um diagrama animado e editável.

<!-- stats:start -->**142 templates across 36 domains**, all CI-validated.<!-- stats:end -->

<p align="center"><img src="../media/demo.gif" alt="Exemplo de template do Quantangle com fluxos animados: uma arquitetura de referência em nuvem cujas conexões pulsam conforme os dados se movem entre os componentes" width="540"></p>
<p align="center"><sub>Exemplo de template aberto no <a href="https://quantangle.ai/templates">Quantangle</a>, capturado do site ao vivo. Todo arquivo JSON neste repositório abre da mesma forma.</sub></p>

Se este repositório for útil para você, uma ⭐ no GitHub ajuda outras pessoas a encontrá-lo. Obrigado!

**Adicione um template em 5 minutos:** veja [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
npm run new -- my-domain my-template-slug   # scaffold
npm run validate                             # the same check CI runs (Node 20+, no dependencies)
npm run validate -- --strict                 # also fail when descriptions omit component labels
npm run test:fixtures                        # check description warnings and --strict behavior
```

Templates aceitos são listados no [marketplace do Quantangle](https://quantangle.ai/templates) com o seu nome, e você recebe a parcela de criador escalonada por valor existente quando forem vendidos ou instalados (veja [ganhos de criadores](https://quantangle.ai/creators)). Este repositório não define termos próprios de pagamento.

## Domínios

| Pasta | Domínio | Templates |
|---|---|---|
| `appsec-models` | Modelos de ameaças de segurança | 8 |
| `aws-architectures` | Arquiteturas de referência AWS | 5 |
| `azure-architectures` | Arquiteturas de referência Azure | 2 |
| `bio-pathways` | Vias de biologia e ciências da vida | 5 |
| `bpmn-processes` | Processos de negócio BPMN | 6 |
| `cloud-reference` | Arquiteturas de referência em nuvem | 3 |
| `data-pipelines` | Pipelines de dados | 6 |
| `devops-cicd` | DevOps e CI/CD | 1 |
| `ecommerce-systems` | Sistemas de e-commerce | 3 |
| `event-streaming` | Streaming de eventos | 1 |
| `fhir-healthcare` | Fluxos de saúde HL7 e FHIR | 4 |
| `fintech-flows` | Fluxos de pagamento fintech | 3 |
| `gcp-architectures` | Arquiteturas de referência Google Cloud | 2 |
| `healthcare-hipaa` | Fluxos de saúde e HIPAA | 5 |
| `identity-iam` | Identidade e acesso | 1 |
| `incident-runbooks` | Runbooks de incidentes | 6 |
| `kubernetes-platform` | Kubernetes e engenharia de plataforma | 6 |
| `legal-process` | Processos jurídicos | 5 |
| `llm-rag-agents` | Arquiteturas de LLM, RAG e agentes | 5 |
| `ml-data-pipelines` | Pipelines de dados e ML | 2 |
| `mlops-platform` | Plataforma MLOps | 4 |
| `network-topologies` | Topologias de rede | 4 |
| `neuroscience` | Neurociência | 13 |
| `observability` | Observabilidade | 1 |
| `org-okr` | Organogramas e OKRs | 3 |
| `org-raci` | Organogramas e RACI | 4 |
| `payments-rails` | Infraestruturas de pagamentos e fintech | 3 |
| `pcb-hardware` | Design de PCB e hardware | 4 |
| `physics-science` | Física e ciência | 5 |
| `product-roadmap` | Roadmaps de produto | 3 |
| `retail-omnichannel` | Varejo e omnichannel | 1 |
| `roadmaps-okrs` | Roadmaps de produto e OKRs | 5 |
| `stride-threat-models` | Modelos de ameaças STRIDE | 3 |
| `supply-chain` | Cadeia de suprimentos e logística | 6 |
| `system-design-interview` | Kit de entrevista de system design | 1 |
| `ux-journeys` | Jornadas de UX | 3 |

## Contribuidores

<a href="https://github.com/Quant-angle-ai/templates/graphs/contributors"><img src="https://contrib.rocks/image?repo=Quant-angle-ai/templates" alt="Contribuidores" /></a>

O mural acima é gerado a partir de commits reais. Teve um template aceito? Você entra nele automaticamente.

<!-- wall:start -->Thank you: [@A3GlS](https://github.com/A3GlS), [@rishav-raj-genx](https://github.com/rishav-raj-genx).<!-- wall:end -->

## Comunidade

Dúvidas e ideias vão para [Discussions](https://github.com/Quant-angle-ai/templates/discussions). Seja gentil: veja o [Código de Conduta](../../CODE_OF_CONDUCT.md).
