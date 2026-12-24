# Product Squad

Squad de discovery e definição de produto com 9 agentes (`productsquad-*`) que roda **antes** da Dev Squad: ela descobre e define o produto — discovery, pesquisa de mercado, estratégia de negócio, marca, UX e marketing — e entrega o pacote de handoff padronizado com `prd.md` e `demanda.md`, para a Dev Squad construir sem recomeçar.

## Fluxograma

![Fluxograma da Product Squad](fluxograma/fluxograma-product-squad.svg)

Fonte editável (Mermaid): [fluxograma-product-squad.mmd](fluxograma/fluxograma-product-squad.mmd)

## Pipeline

Intake (Lead) → **GR1** → Discovery ∥ Pesquisa de Mercado → Estratégia de Negócio → Marca ∥ UX Design ∥ Marketing/GTM (em paralelo) → PRD Writer → gate do Validator → **GR3** → **GR4** → Handoff para a Dev Squad (pacote completo: dossiê, mercado, personas, marca, marketing, fluxos e telas, `prd.md`, `demanda.md`).

## Guard rails do fluxo (GR1–GR5, aprovados por Igor em 2026-12-24)

- **GR1 — Completude do intake:** antes de qualquer etapa, o lead verifica se o material recebido basta para trabalhar (identidade do negócio, contato, produtos/serviços, material visual). Se faltar algo essencial, ele gera a lista de perguntas ao cliente, **estaciona a demanda** no manifesto com o motivo e não roda nenhuma etapa com material insuficiente — nunca preencher a lacuna com invenção.
- **GR2 — Saída do loop do Validator:** teto de 3 devoluções por gate; na terceira reprovação o veredito vira BLOQUEADO e a demanda **escala para decisão humana** (lead/Igor) com o histórico — nunca continuar girando nem aprovar por cansaço.
- **GR3 — Autorização do material do cliente:** fotos, logo, depoimentos e qualquer material do cliente só entram no pacote (e depois no produto) com autorização de uso do cliente registrada no manifesto. Sem autorização, o pacote fica retido antes do handoff.
- **GR4 — Checkpoint humano do PRD:** com o APROVADO do validator, o pacote vai a Igor, que aprova o PRD (ou pede ajustes, que voltam ao PRD Writer) **antes** do handoff para a Dev Squad e de qualquer apresentação ao cliente.
- **GR5 — Veracidade transversal (vale em todas as etapas):** é o contrato de evidência da squad aplicado ao fluxo inteiro — fato confirmado com fonte, inferência e suposição a confirmar sempre rotulados; preço, prazo e garantia só entram com fonte confirmada; pesquisa de mercado sempre com fonte e data. Os limites da v1 ficam explícitos nas etapas: marca é guia/direções, sem logo final; marketing é plano e copy base, sem executar campanha.
