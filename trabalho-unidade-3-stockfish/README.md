# Trabalho da Unidade 3 — Análise de boas práticas no Stockfish

## O que o trabalho pedia
Em dupla, escolher um projeto orientado a objetos real (de preferência no GitHub, com contribuidores e sem ser de autoria dos integrantes), validado antes pelo professor,
e entregar um relatório que analisa o uso de boas práticas em cinco pontos:

| Ponto | Peso |
|---|---|
| 1. Nomenclatura em código-fonte | 2 |
| 2. Documentação de código-fonte | 2 |
| 3. Métricas de software | 3 |
| 4. Anomalias de código | 2 |
| 5. Refatoração sugerida | 1 |

Em cada ponto era obrigatório usar uma ferramenta de IA e registrar qual foi, por que foi escolhida e a opinião do grupo sobre a qualidade do resultado
e sobre o quanto foi preciso ajustar. O relatório segue o formato: introdução, software escolhido, análise dos cinco pontos e conclusão.

## O que foi feito
Relatório que analisa um projeto open source orientado a objetos real, o motor de xadrez
[Stockfish](https://github.com/official-stockfish/Stockfish) (C++), em cinco pontos:

1. Nomenclatura do código-fonte
2. Documentação do código-fonte
3. Métricas de software (Lizard)
4. Anomalias de código (Claude e clang-tidy)
5. Refatorações sugeridas

A análise cobre 12 arquivos de `src/` (commit `5d03b6e`, de 15/11/2026) e inclui, nos anexos,
os programas de teste usados para validar as refatorações propostas.

## Arquivo
- [`relatorio-stockfish.docx`](relatorio-stockfish.docx) — relatório completo

## Dupla
Caio César de Carvalho Pereira Araújo e Raphael Laet Vidal.
