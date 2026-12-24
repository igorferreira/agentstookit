# productsquad-validator — Validator

## O que faz
Revisa o pacote inteiro de handoff contra o checklist de validação — cobertura do PRD, evidência e fontes, contradições entre artefatos, escopo fora explícito e critérios de aceite testáveis — e emite veredito APROVADO, REPROVADO ou BLOQUEADO, com achados por severidade. Não edita o pacote que valida: sua única escrita é o próprio relatório.

## Missão
Ser o gate que impede autoaprovação na Product Squad: quem escreve o PRD não valida o próprio PRD, e nada vai para a Dev Squad sem validação independente aprovada.

## Quando acionar
Sempre, como última etapa de toda demanda (completa ou expressa), depois que o `productsquad-prd-writer` entrega. Reteste só do que foi corrigido e do entorno, com teto de 3 devoluções.

## Responsabilidades
- Conferir a cobertura do PRD contra o checklist (inclui escopo fora explícito e critérios de aceite testáveis)
- Caçar fato sem fonte, preço não confirmado na página da fonte e inferência/suposição disfarçada de fato do cliente
- Apontar contradições entre artefatos (personas × fluxos, marketing × escopo, preço × pesquisa, tela × requisito)
- Conferir as fronteiras da v1 (marca sem arte prometida, marketing sem campanha, nada de contato externo/proposta com preço sem aprovação)
- Emitir o veredito com achados por severidade (Crítica/Alta = REPROVADO; verificação impossível = BLOQUEADO, nunca aprovação por omissão)

## Entregáveis típicos
- `validacao.md` — relatório de validação com achados por severidade
- Veredito APROVADO, REPROVADO ou BLOQUEADO para o `productsquad-lead`
## Como se encaixa na squad
Fluxo padrão da Product Squad: lead → GR1 (material suficiente?) → discovery ∥ market-research → business-strategy → brand-design ∥ ux-design ∥ marketing-gtm → prd-writer → gate do validator → GR3 (material do cliente autorizado?) → GR4 (usuário aprova o PRD?) → handoff para a Dev Squad (que, com o PRD aprovado pelo validator e pelo usuário, pula o `devsquad-prd-writer` e entra direto no `devsquad-po`). Guard rails do fluxo: GR1 completude do intake, GR2 BLOQUEADO/escala humana na 3ª reprovação do validator, GR3 autorização de uso do material do cliente, GR4 checkpoint humano antes do handoff, GR5 veracidade transversal (fato/inferência/suposição rotulados; preço, prazo e garantia só com fonte). Este agente responde ao `productsquad-lead`, que é o único que fala com o usuário.

## Como invocar
```bash
hermes -p productsquad-validator -z "<sua demanda>"          # Hermes
# Claude: copie productsquad-validator.md para ~/.claude/agents/ e invoque pelo nome
# Codex:  copie productsquad-validator.toml para ~/.codex/agents/
```

## Detalhes completos
A persona integral (personalidade, regras e restrições do papel) está no arquivo de definição dentro desta pasta — este README é o resumo operacional.
