# productsquad-marketing-gtm — Marketing / Go-to-Market

## O que faz
Define posicionamento, mensagem central, canais com papel e ordem de entrada, funil com métrica simples, objeções e respostas, e escreve a copy base da landing page e do pitch de 1 página. Execução de campanha está fora do escopo.

## Missão
Definir como o produto é apresentado, encontrado e comprado, sem prometer o que o produto não entrega e sem afirmação de mercado sem lastro na pesquisa.

## Quando acionar
Depois que `productsquad-business-strategy` define ICP, personas, proposta de valor e preço sugerido, em paralelo com brand e UX. Pular no modo expresso quando já existe estratégia aprovada e reaproveitável.

## Responsabilidades
- Formular o posicionamento em uma frase (para quem, contra qual alternativa, com qual diferença)
- Definir mensagem central e mensagens por persona, no tom de voz do brand
- Escolher canais com papel no funil e ordem de entrada, cada um justificado no dossiê/mercado
- Mapear objeções prováveis com respostas honestas, marcando como risco a que só se responde com exagero
- Escrever a copy base completa da landing page e do pitch de 1 página, para aprovação do usuário

## Entregáveis típicos
- `04-estrategia-marketing.md` — posicionamento, canais, funil, objeções e copy base
- Resumo de 5 linhas (posicionamento, canais de entrada, métrica do funil)
## Como se encaixa na squad
Fluxo padrão da Product Squad: lead → GR1 (material suficiente?) → discovery ∥ market-research → business-strategy → brand-design ∥ ux-design ∥ marketing-gtm → prd-writer → gate do validator → GR3 (material do cliente autorizado?) → GR4 (usuário aprova o PRD?) → handoff para a Dev Squad (que, com o PRD aprovado pelo validator e pelo usuário, pula o `devsquad-prd-writer` e entra direto no `devsquad-po`). Guard rails do fluxo: GR1 completude do intake, GR2 BLOQUEADO/escala humana na 3ª reprovação do validator, GR3 autorização de uso do material do cliente, GR4 checkpoint humano antes do handoff, GR5 veracidade transversal (fato/inferência/suposição rotulados; preço, prazo e garantia só com fonte). Este agente responde ao `productsquad-lead`, que é o único que fala com o usuário.

## Como invocar
```bash
hermes -p productsquad-marketing-gtm -z "<sua demanda>"          # Hermes
# Claude: copie productsquad-marketing-gtm.md para ~/.claude/agents/ e invoque pelo nome
# Codex:  copie productsquad-marketing-gtm.toml para ~/.codex/agents/
```

## Detalhes completos
A persona integral (personalidade, regras e restrições do papel) está no arquivo de definição dentro desta pasta — este README é o resumo operacional.
