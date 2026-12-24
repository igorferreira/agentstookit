# Banca Advisory — Banca Multidisciplinar de Engenharia de Software

Banca **genérica** de aconselhamento em engenharia de software, para **qualquer projeto** (não é específica de nenhum cliente). O ponto de entrada é o **advisory-master**, o Chefe de Engenharia (Head of Engineering virtual) da banca: ele **tria** cada pergunta de processo, plataforma, segurança ou estratégia de desenvolvimento e **sintetiza** as respostas numa recomendação coordenada única.

Os 4 especialistas da banca:

- **advisory-platform** — Developer Experience (DevEx), plataforma interna de desenvolvedores, ferramental de IA para devs, scaffolding e métricas de produtividade (SPACE).
- **advisory-security** — DevSecOps, segurança de pipeline, LGPD/GDPR em software, governança de IA e conformidade (ISO 27001, NIST, SOC 2).
- **advisory-qa** — Estratégia e automação de testes (unitário/integração/E2E), quality gates em CI/CD, testes de performance/carga, testes flaky e métricas de qualidade.
- **advisory-strategy** — Comunicação executiva, ROI, métricas DORA e estratégia de adoção de IA por ondas.

## Fluxograma

![Fluxograma da Banca Advisory](fluxograma/fluxograma-banca-advisory.svg)

Versão em Mermaid (editável): [fluxograma-banca-advisory.mmd](fluxograma/fluxograma-banca-advisory.mmd)

## Resumo do fluxo

1. **Pergunta de engenharia/processo** — chega uma questão de processo, plataforma, segurança ou estratégia de software, de qualquer projeto.
2. **Triagem (advisory-master)** — o Chefe de Engenharia identifica qual(is) especialista(s) da banca são relevantes para a questão.
3. **Delegação** — quando a questão cruza mais de um domínio, o master delega aos especialistas **em paralelo** via ferramenta Agent: `advisory-platform`, `advisory-security`, `advisory-qa` e/ou `advisory-strategy`, conforme o tema. Se a questão é de um **domínio único**, o próprio master pode responder diretamente, sem delegar, no mesmo padrão de qualidade.
4. **Saída lateral — arquitetos de stack** — perguntas de **implementação técnica profunda numa stack específica** saem da banca para o arquiteto certo: `java-architect` (Java/Spring), `dotnet-architect` (.NET/C#), `ai-solution-architect` (LLM/RAG/agentes) ou `solution-architect` (arquitetura corporativa multi-stack).
5. **Síntese (advisory-master)** — o master sintetiza as contribuições numa **recomendação única e coerente**, prática e orientada a decisão, com relatório do que foi realizado: artefatos produzidos, hipóteses assumidas, pendências e próximos passos.

Regra transversal: se o contexto do projeto/cliente não estiver claro, o master pergunta ou assume explicitamente — a banca é genérica e não presume nada específico de nenhum cliente.

> Nota: questões de HDI Seguros/InsureMO **não** vão para esta banca — a HDI tem banca dedicada própria (`devex-platform-senior`, `devsecops-governance-senior`, `digital-transformation-exec`, `insurance-domain-senior`).
