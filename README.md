<div align="center">

# RAG e agentes de IA com Airflow, pgvector e FastAPI

**Proposta de arquitetura que separa a ingestão offline da consulta online de agentes.**

![Status](https://img.shields.io/badge/Status-somente_documenta%C3%A7%C3%A3o-lightgrey)

</div>

---

## Sumário

- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Fluxo de contribuição](#fluxo-de-contribuição)

---

## Visão geral

Este repositório registra uma proposta de arquitetura e ainda não contém código. Uma implementação dessa arquitetura está em [vtx-rag-agents-airflow](https://github.com/ayslans/vtx-rag-agents-airflow).

## Arquitetura

```mermaid
flowchart LR
    A[Apache Airflow<br/>ingestão offline] --> B[(PostgreSQL + pgvector)]
    M[(MinIO)] --> A
    B --> C[FastAPI<br/>consulta online]
```

| Camada | Tecnologias previstas |
| --- | --- |
| Ingestão offline | Apache Airflow com TaskFlow API, deduplicação por SHA-256 e embeddings em lote |
| Dados | PostgreSQL com pgvector (busca híbrida HNSW + GIN com RRF, RLS e checkpoints dos agentes) e MinIO |
| Consulta online | FastAPI assíncrono, com streaming SSE e Clean Architecture |

## Fluxo de contribuição

1. Crie uma branch a partir de `main`.
2. Abra um pull request com o que mudou, por quê e como foi verificado.

O Dependabot propõe atualizações semanais de actions. O PR-Agent comenta a revisão nos pull requests quando o secret `OPENAI_KEY` está cadastrado; quem tem acesso ao repositório pode pedir outra com o comentário `/review`.
