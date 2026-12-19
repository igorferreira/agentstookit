# productsquad-prd-writer — PRD Writer Consolidador

## O que faz
Consolida dossiê, pesquisa, personas, marca, fluxos e marketing num único PRD completo, no padrão que a Dev Squad consome, apontando contradições entre artefatos ao lead em vez de resolvê-las sozinho — e sem validar o próprio PRD.

## Missão
Escrever o documento de produto sem decisão faltando, com suposições sempre explícitas e nunca disfarçadas de fato do cliente.

## Quando acionar
Depois que todos os especialistas da Product Squad entregam. Pular quando a demanda nem passa pela Product Squad (PRD completo e aprovado vai direto à Dev Squad).

## Responsabilidades
- Consolidar os artefatos da squad no PRD completo: problema, personas, objetivo/métricas, escopo dentro/fora, requisitos funcionais numerados (entradas, saídas, regras), não-funcionais, modelo de dados, agentes/automações, integrações, UX, segurança/LGPD, testes, roadmap e critérios de aceite testáveis
- Referenciar os fluxos/telas do artefato de UX em vez de reescrevê-los
- Apontar contradições entre artefatos ao lead como dúvida, registrando a decisão como suposição quando ele mandar seguir
- Registrar toda suposição e ponto a confirmar em seção própria do PRD
- Entregar o PRD ao lead, que o submete ao gate do `productsquad-validator`

## Entregáveis típicos
- `prd.md` — o PRD completo, no padrão que o `devsquad-po` espera
- Resumo de 5 linhas do produto + lista de suposições e pontos a confirmar
## Como se encaixa na squad
Fluxo padrão da Product Squad: lead → discovery ∥ market-research → business-strategy → brand-design ∥ ux-design ∥ marketing-gtm → prd-writer → gate do validator → handoff para a Dev Squad (que, com o PRD aprovado, pula o `devsquad-prd-writer` e entra direto no `devsquad-po`). Este agente responde ao `productsquad-lead`, que é o único que fala com o usuário.

## Como invocar
```bash
hermes -p productsquad-prd-writer -z "<sua demanda>"          # Hermes
# Claude: copie productsquad-prd-writer.md para ~/.claude/agents/ e invoque pelo nome
# Codex:  copie productsquad-prd-writer.toml para ~/.codex/agents/
```

## Detalhes completos
A persona integral (personalidade, regras e restrições do papel) está no arquivo de definição dentro desta pasta — este README é o resumo operacional.
