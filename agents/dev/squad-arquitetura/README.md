# Squad de Arquitetura

Squad de arquitetura formada por quatro perfis Hermes independentes, coordenada pelo `solution-architect`. Atende demandas transversais e multi-stack: o coordenador analisa e decompõe, delega a profundidade a cada arquiteto especialista via Kanban e consolida tudo numa recomendação única.

## Membros

| Perfil | Papel |
|---|---|
| `solution-architect` | Coordenador — arquitetura de soluções e corporativa ponta a ponta; decompõe, delega, resolve divergências e consolida |
| `java-architect` | Especialista Java — JVM, Spring/Spring Boot, JPA/Hibernate, arquitetura hexagonal e modernização Java |
| `dotnet-architect` | Especialista .NET — C#, ASP.NET Core, EF Core, Azure e modernização de .NET Framework |
| `ai-solution-architect` | Especialista de IA — LLMs, RAG, agentes, MCP e governança de IA |

## Fluxograma

![Fluxograma da Squad de Arquitetura](fluxograma/fluxograma-squad-arquitetura.svg)

Fonte editável (Mermaid): [fluxograma-squad-arquitetura.mmd](fluxograma/fluxograma-squad-arquitetura.mmd)

## Resumo do fluxo

1. **Demanda multi-stack / transversal** — o `solution-architect` (coordenador) recebe a demanda que envolve múltiplos sistemas, times ou stacks.
2. **Análise e decomposição** — o coordenador inspeciona o projeto real com evidências, levanta negócio, requisitos funcionais e não funcionais e restrições, e decompõe o pedido em sub-tarefas delimitadas.
3. **Delegação via Kanban** — uma task por sub-tarefa no board `arquitetura`, com `--assignee` no especialista certo e o template da squad (objetivo, contexto, evidências, escopo, fora do escopo, restrições, entregável e critérios de aceitação); `--parent` quando há dependência entre tasks. Não há A2A nativo no Hermes: a comunicação entre perfis é o Kanban (`delegate_task` é só subagente interno de cada perfil).
4. **Especialistas em paralelo** — `java-architect`, `dotnet-architect` e `ai-solution-architect` aprofundam cada frente e devolvem o parecer com evidências via Kanban. Contexto insuficiente ou questão fora do escopo volta como pergunta específica ou bloqueio, para o coordenador re-rotear.
5. **Consolidação** — o coordenador preserva os pareceres na íntegra, identifica concordâncias e divergências, resolve conflitos com justificativa técnica (não por hierarquia) e nunca oculta riscos levantados.
6. **Recomendação única** — alternativas (2 a 4) comparadas, recomendação justificada, RNFs e segurança considerados, plano incremental e validável e próximos passos.

Transversal a todas as etapas: fatos, inferências e hipóteses sempre separados e rotulados, e segurança aplicada por padrão.
