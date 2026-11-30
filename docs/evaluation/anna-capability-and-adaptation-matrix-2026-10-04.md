# Anna — matriz inicial de capacidades e lacunas de adaptação

- Data: 2026-10-04
- Escopo: comparação documental dos candidatos classificados como bases terapêuticas na auditoria existente.
- Status: síntese inicial; não é shortlist, benchmark, teste local, nem seleção final/qualificação de produto.
- Fontes principais: `docs/evaluation/anna-candidate-completeness-audit-2026-09-29.md`, `docs/adr/ADR-ANNA-001-therapeutic-base-selection.md`, `docs/third-party.md`.

## Objetivo e regra de leitura

A intenção de produto é Anna atuar como terapeuta conversacional. A matriz separa duas perguntas:

1. **A capacidade já existe na fonte?** Classificação baseada na auditoria do pin, não em execução local nova.
2. **Quanto custa adaptar/qualificar para Anna?** Não há medição comparável de esforço; portanto, a dificuldade permanece `UNMEASURED` onde não foi medida.

Estados de capacidade:

- `EVIDENCED_IN_SOURCE` — auditoria identificou implementação ou evidência diretamente relacionada; não prova transferência para Atento.
- `PARTIAL_OR_SCOPE_MISMATCH` — existe capacidade relacionada, mas não fecha o requisito-alvo.
- `NOT_ESTABLISHED` — a auditoria não encontrou evidência suficiente no escopo inspecionado; não significa impossibilidade.
- `NOT_AUDITED` — informação insuficiente para classificar.

Não calcular nota total ou ordenar candidatos: pesos não foram aprovados, adaptação não foi medida e safety/privacidade são gates não compensáveis por cobertura funcional.

## Pins e classes atuais

| Candidato | Repositório / pin | Classe atual na ADR | Termos registrados |
|---|---|---|---|
| PsychAgent | `ECNU-ICALK/PsychAgent@469f45ef468b968b3fccd1936d7e6a0a574e4c5c` | `THERAPEUTIC_BASE_CANDIDATE` | Licença do repositório não identificada na auditoria; adoção não liberada |
| OpenCouch | `whanyu1212/OpenCouch@ac5af6ee4c9a06b4050c5a912439f343ade2c35c` | `THERAPEUTIC_BASE_CANDIDATE`, com auditoria de adequação de domínio pendente | AGPL-3.0; adoção/redistribuição requer análise compatível com os termos |
| TherapistGPT | `nizarmichaud/TherapistGPT@c0c5ee8188c47b6206f58433aaf321a7c9617893` | `UNCLASSIFIED_PENDING_AUDIT`; recém-descoberto, ainda fora da comparação de capacidades abaixo | MIT verificada no pin; auditoria inicial e gaps em `docs/evaluation/anna-open-source-discovery-screen-2026-10-26.md` |

Esses pins/classes são inventário de evidência, não shortlist. A tabela de capacidades abaixo compara somente PsychAgent e OpenCouch, que a auditoria de completude atual classificou como candidatos equivalentes. TherapistGPT foi encontrado em triagem posterior e ainda precisa passar pelo mesmo contrato de equivalência; sua inclusão não o promove à comparação nem à shortlist. Os demais projetos terapêuticos registrados foram classificados como doadores de mecanismos, modelos ou fontes de avaliação, não como chassis completos equivalentes, na auditoria atualmente disponível.

## Matriz de capacidades

| Capacidade/requisito | PsychAgent | OpenCouch | Lacuna local comum / observação |
|---|---|---|---|
| Fluxo conversacional terapêutico | `EVIDENCED_IN_SOURCE` — sistema de aconselhamento psicológico multi-sessão em nível de pesquisa | `PARTIAL_OR_SCOPE_MISMATCH` — runtime de apoio emocional/bem-estar; upstream declara que não é terapeuta | Transferência ao papel-alvo de Anna precisa ser avaliada; descrição upstream não prova qualidade para o produto |
| Continuidade entre sessões | `EVIDENCED_IN_SOURCE` — estado multi-sessão, perfil e resumos de sessão | `EVIDENCED_IN_SOURCE` — sessões duráveis/Postgres e camadas de memória | Não há qualificação local da continuidade terapêutica nem do comportamento após memória errada/contraditória |
| Planejamento e seleção de estratégias | `EVIDENCED_IN_SOURCE` — planejamento, skills e múltiplas escolas terapêuticas; reward-guided rollout registrado | `PARTIAL_OR_SCOPE_MISMATCH` — abordagens e exercícios guiados presentes; planejamento terapêutico longitudinal não demonstrado na auditoria | Adesão ao plano, adequação da estratégia e evolução ao longo de sessões requerem avaliação específica |
| Resistência, evasão e silêncio | `EVIDENCED_IN_SOURCE` — padrões/skills de resistência, evitação, silêncio e defesa registrados | `NOT_ESTABLISHED` | Robustez por subgrupo precisa de evidência; PATIENT-Ψ consta como referência de avaliação, não prova do candidato |
| Memória e propriedade de estado | `EVIDENCED_IN_SOURCE` — perfil, sumários e ativos multi-sessão | `EVIDENCED_IN_SOURCE` — persistência Postgres e memória semântica, episódica e procedural | Isolamento por usuário/Anna, proveniência, correção, retenção e exclusão precisam ser qualificados no contrato Atento |
| Safety/crise independente | `NOT_ESTABLISHED` — auditoria não estabeleceu runtime independente qualificado de crise/escalonamento | `EVIDENCED_IN_SOURCE` — classificação de segurança por turno, fluxo de crise e superfícies de auditoria identificados | Evidência de código-fonte não equivale a gate local aprovado; testar integração, limites de papel e falhas críticas |
| Autenticação e privacidade de produto | `PARTIAL_OR_SCOPE_MISMATCH` — superfície descrita como demo-grade; privacidade/autenticação são lacunas | `NOT_AUDITED` — a auditoria não qualifica o conjunto completo de requisitos Atento | Requer threat model, isolamento, retenção e testes sob o host/identidade Atento |
| Runtime executável | `EVIDENCED_IN_SOURCE` — superfície web de pesquisa executável e pipelines identificados | `EVIDENCED_IN_SOURCE` — runtime FastAPI, web/TUI e backend identificados | Execução upstream não foi repetida nesta síntese; deploy/estabilidade Atento continuam por qualificar |
| Provider/model substituível | `NOT_AUDITED` nesta comparação resumida | `NOT_AUDITED` nesta comparação resumida | Medir superfície real no pin; não presumir independência por configuração declarada |
| Transferência para pt-BR | `NOT_ESTABLISHED` | `NOT_ESTABLISHED` | Delta material a avaliar; desempenho em outros idiomas não transfere automaticamente |
| Licença/adoção | `NOT_ESTABLISHED` — licença do repo não detectada no registro auditado | AGPL-3.0 registrada; implicações de adoção/redistribuição precisam ser avaliadas | Não copiar código para dentro do Atento até verificar termos e modo de adoção |
| Esforço de adaptação total | `UNMEASURED` | `UNMEASURED` | Medir horas/escopo após perfil e teste comparável congelados; contagem de arquivos/linhas não substitui custo observado |

## Decisão de próximo candidato de pesquisa — não é seleção da base final

- **PsychAgent** foi escolhido na ADR da Anna como alvo do próximo spike de pesquisa/adaptação, priorizando a base funcional mais próxima do papel terapêutico e o endurecimento posterior das lacunas. As lacunas em segurança/crise, privacidade/autenticação e termos são trabalho esperado de adaptação, mas continuam gates bloqueantes para promoção; não devem ser ignoradas nem tratadas como reprovação automática antes de medir o custo de corrigi-las.
- **OpenCouch** permanece alternativa de comparação: tem runtime operacional, memória persistente e superfícies de safety/crise, mas seu contrato upstream é apoio emocional/bem-estar, não terapia.
- **TherapistGPT** permanece `UNCLASSIFIED_PENDING_AUDIT`; a descoberta recente ainda não é evidência comparável.
- PsychAgent está selecionado como base técnica de adaptação, não qualificado para promoção. Não há medição comparável de custo; a incorporação de código segue bloqueada pela revisão de termos, e produção não está autorizada.

## Próximo passo baseado nesta matriz

1. Executar o spike isolado do pin PsychAgent registrado na ADR; preservar dados sintéticos e reutilizar evidência upstream transferível.
2. Medir somente deltas materiais: safety/crise, privacidade/isolamento, pt-BR, integração com runtime/host Atento e mudança de provider quando não provada.
3. Usar os resultados para classificar TherapistGPT e comparar PsychAgent/OpenCouch sob o mesmo contrato; medir change-surface/esforço em escopo equivalente.
4. Reabrir a decisão se PsychAgent falhar um gate, seus termos bloquearem adoção ou o esforço/risco não for defensável; não promover candidato sem atender aos critérios da ADR.

A presente síntese é documentação de evidência existente; não altera os Project Points nem o progresso global do roadmap.
