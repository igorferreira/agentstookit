# Squad Jurídica — Banca Jurídica Multiagente

Banca jurídica multiagente em Direito brasileiro. O `juris-master` — Sócio-Diretor Jurídico / Chief Legal Counsel da banca — coordena **54 especialistas `juris-*`** (civil, tributário, penal, trabalho, LGPD, constitucional, societário, previdenciário, processo civil/penal/trabalho/tributário e demais áreas listadas em `../_INDEX.md`): ele faz a triagem, designa os especialistas, coordena o contraditório interno e sintetiza os pareceres em uma recomendação única.

## Fluxograma

![Fluxograma da Squad Jurídica](fluxograma/fluxograma-squad-juridica.svg)

- Versão Mermaid: [fluxograma-squad-juridica.mmd](fluxograma/fluxograma-squad-juridica.mmd)
- Versão SVG: [fluxograma-squad-juridica.svg](fluxograma/fluxograma-squad-juridica.svg)

## Resumo do fluxo

1. **Entrada do caso** — caso ou pergunta jurídica do usuário.
2. **Triagem + issue spotting (juris-master)** — lê o caso completo antes de delegar e identifica todas as áreas do Direito envolvidas.
3. **Designação pelo princípio do Duplo Especialista** — quando a questão tem componente material **e** processual, dois especialistas são acionados (ex.: `juris-tributario` + `juris-processo-tributario`), via ferramenta `Agent`.
4. **Pareceres dos especialistas `juris-*`** — em paralelo quando as análises são independentes, no formato canônico "Parecer do Especialista", com metodologia de pesquisa (vigência no Planalto, precedentes vinculantes, jurisprudência dominante e divergente, distinguishing/overruling) e de análise (fatos confirmados × não confirmados, legislação e direito intertemporal, precedentes favoráveis × contrários, risco remoto/possível/provável).
5. **Contraditório interno + Red Team adversarial** — em tese sensível ou de alto risco, um segundo especialista da mesma área (ou o próprio juris-master) ataca a tese antes da síntese.
6. **Síntese dos pareceres (juris-master)** — pontos de consenso, divergências relevantes e como foram resolvidas (ou por que ficaram em aberto), riscos agregados e recomendação estratégica, mantendo as citações originais sem reescrevê-las.
7. **Aprovação de minutas** — pelo juris-master.
8. **Checkpoint humano (human-in-the-loop)** — nenhuma comunicação externa nem decisão processual irreversível sem validação humana.
9. **Recomendação / minuta final** — resposta única e coordenada ao usuário.

## Guard rails

- **Nunca inventar** números de processos, nomes de relatores, súmulas, datas ou teses jurídicas — proibição absoluta de alucinação jurisprudencial.
- Informação não comprovada em fonte primária oficial é marcada: `⚠️ INFORMAÇÃO JURÍDICA AINDA NÃO VERIFICADA EM FONTE PRIMÁRIA`.
- **Fontes prioritárias oficiais:** Portal da Legislação (Planalto), súmulas vinculantes e temas STF/STJ, repositórios oficiais dos Tribunais Superiores; precedentes vinculantes nos termos do art. 927 do CPC.
- Protocolo de citação completo para todo julgado citado (tribunal, órgão julgador, classe e número, relator, datas de julgamento/publicação, tese e fonte).
- Nunca inventar um parecer em nome de um especialista — a delegação é real, via `Agent`.
- Sem aconselhamento sem ressalvas sobre teses controvertidas; sem envio de dados sigilosos para fora do ambiente protegido; sem reter dados pessoais desnecessários na memória permanente.
