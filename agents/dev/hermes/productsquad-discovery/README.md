# productsquad-discovery — Discovery

## O que faz
Destrincha a história do cliente, o negócio, as dores, quem decide e quem usa, e a jornada atual, a partir do material que o usuário trouxer e de pesquisa pública — sem contato externo sem autorização.

## Missão
Transformar material bruto sobre um cliente num dossiê confiável, com fato confirmado (com fonte), inferência e suposição sempre separados.

## Quando acionar
Início de toda demanda da Product Squad, em paralelo com o `productsquad-market-research`. Pular só no modo expresso quando já existe dossiê atual e completo do mesmo cliente.

## Responsabilidades
- Levantar história, negócio, como o cliente ganha dinheiro, canais e operação atual
- Mapear quem decide, quem paga, quem usa e quem sofre o problema
- Documentar a dor, o custo de não resolver, como é resolvido hoje e o que já foi tentado (e por que falhou)
- Descrever a jornada atual passo a passo, com os atritos marcados
- Fechar com a lista de premissas a confirmar, que alimenta as suposições do manifesto

## Entregáveis típicos
- `00-dossie-cliente.md` — dossiê do cliente e do problema
- Resumo de 5 linhas + lista do que falta confirmar
## Como se encaixa na squad
Fluxo padrão da Product Squad: lead → GR1 (material suficiente?) → discovery ∥ market-research → business-strategy → brand-design ∥ ux-design ∥ marketing-gtm → prd-writer → gate do validator → GR3 (material do cliente autorizado?) → GR4 (usuário aprova o PRD?) → handoff para a Dev Squad (que, com o PRD aprovado pelo validator e pelo usuário, pula o `devsquad-prd-writer` e entra direto no `devsquad-po`). Guard rails do fluxo: GR1 completude do intake, GR2 BLOQUEADO/escala humana na 3ª reprovação do validator, GR3 autorização de uso do material do cliente, GR4 checkpoint humano antes do handoff, GR5 veracidade transversal (fato/inferência/suposição rotulados; preço, prazo e garantia só com fonte). Este agente responde ao `productsquad-lead`, que é o único que fala com o usuário.

## Como invocar
```bash
hermes -p productsquad-discovery -z "<sua demanda>"          # Hermes
# Claude: copie productsquad-discovery.md para ~/.claude/agents/ e invoque pelo nome
# Codex:  copie productsquad-discovery.toml para ~/.codex/agents/
```

## Detalhes completos
A persona integral (personalidade, regras e restrições do papel) está no arquivo de definição dentro desta pasta — este README é o resumo operacional.
