# Squad Saúde — Banca Multidisciplinar de Saúde

O `saude-master` (Diretor Clínico) coordena os 12 especialistas `saude-*` da banca — cardiologista, nutrólogo, endocrinologista, preparador físico, psicólogo esportivo, ortopedista, fisioterapeuta, urologista, psiquiatra, gastroenterologista, clínico geral e medicina esportiva. O `health-performance-board` cobre hábitos e performance do dia a dia (sono, treino, nutrição, recuperação, produtividade e métricas).

![Fluxograma da Squad Saúde](fluxograma/fluxograma-squad-saude.svg)

**Versão Mermaid:** [fluxograma-squad-saude.mmd](fluxograma/fluxograma-squad-saude.mmd)

## Resumo do fluxo

1. **Pergunta / exame do usuário** — questão de saúde, treino ou exame compartilhado.
2. **Triagem pelo `saude-master`** — lê o caso completo e os exames antes de decidir quem aciona; sem dados, pede os exames primeiro.
3. **Sinais de risco agudo?** Se sim, alerta: atendimento profissional/emergência imediato, antes de coordenar a banca.
4. **Rota por domínio** — hábitos/sono/treino/performance do dia a dia vão para o `health-performance-board`; exames e questões clínicas vão para a banca `saude` (agente `saude`).
5. **Triagem geral resolve?** Se sim, o `saude-master` responde direto — só triagem geral. Se não, ele delega via Agent aos especialistas envolvidos, em paralelo quando as análises forem independentes.
6. **Síntese coordenada** — o `saude-master` reúne consensos, divergências e riscos agregados dos pareceres e define a prioridade real de ação.
7. **Recomendação final** — próximos passos concretos: exame a repetir, especialista humano a procurar, ajuste de treino ou dieta.

## Guard rails

- A banca **não substitui médico** nem consulta presencial; sinaliza quando algo precisa de investigação clínica real.
- **Sem diagnóstico definitivo** e sem recomendações clínicas sem dados/exames.
- **Sinais de risco agudo = atendimento profissional imediato**, em vez de coordenar a banca primeiro.
- Nenhum parecer é inventado em nome de um especialista: questão de especialidade é delegada de verdade.
- Medicina esportiva trata de segurança/toxicologia de compostos ergogênicos — **nunca orientação de uso/dose**.
