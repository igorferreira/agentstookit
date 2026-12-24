# Dev Squad

Squad de construção com 11 agentes `devsquad-*`: recebe o PRD e constrói a entrega de ponta a ponta, com gates de QA, Security, DevSecOps e Reviewer antes de qualquer coisa ser declarada pronta.

![Fluxograma da Dev Squad](fluxograma/fluxograma-dev-squad.svg)

- Fluxograma em Mermaid: [fluxograma-dev-squad.mmd](fluxograma/fluxograma-dev-squad.mmd)
- Imagem: `fluxograma/fluxograma-dev-squad.svg` (PNG gerado localmente a partir do SVG)

## Pipeline

1. **Lead** — orquestra a squad em modo loop: recebe a demanda, quebra em tarefas, coordena os demais e fecha o ciclo.
2. **PRD Writer** — etapa zero **opcional**: escreve o PRD quando a demanda chega como ideia bruta. É pulada quando já existe um PRD completo e aprovado (por exemplo, vindo da Product Squad) — nesse caso o trabalho vai direto ao PO.
3. **PO** — histórias de usuário priorizadas, critérios de aceite em BDD e escopo explícito de MVP.
4. **Architect** — spec técnica, contratos de API em OpenAPI quando aplicável, ADRs e decisões de stack justificadas.
5. **Backend ∥ Frontend** — implementação em paralelo, cada um com seus testes; em sites, o Frontend aplica a skill `site_effects`.
6. **Gates em paralelo — QA + Security + DevSecOps** — cada um com veredito próprio (APROVADO, REPROVADO ou BLOQUEADO). Achado de severidade crítica ou alta bloqueia: o trabalho volta para Backend/Frontend corrigir, com teto de 3 devoluções por gate; na terceira reprovação, o Lead escala para Igor com o histórico.
7. **Reviewer** — gate final de código, com itens bloqueantes apontados com arquivo e motivo.
8. **Checkpoint humano** — PR, merge, deploy e smoke test pós-deploy **só acontecem com aprovação explícita do Igor**. Sem essa aprovação, nada vai para produção.
9. **Produção (DevSecOps fecha)** — PR/merge, deploy com feature flag quando houver risco e smoke test pós-deploy.
10. **Strategy** — resumo executivo da entrega para stakeholders, com valor de negócio e métricas (DORA apenas quando a entrega chegou a produção).

## Modo loop (transversal)

A squad roda em loop contínuo até concluir todas as demandas da fila. Demanda travada é estacionada no manifesto (`demanda.md`), com motivo e o que a destrava, sem travar a fila. Dúvidas materiais são agrupadas e apresentadas a Igor de uma vez, não pingadas etapa a etapa.
