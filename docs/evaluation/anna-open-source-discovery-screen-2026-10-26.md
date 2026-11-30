# Anna — triagem de descoberta de projetos open source

- Data da busca: 2026-10-26
- Status: triagem documental inicial; universo continua incompleto.
- Escopo: encontrar projetos que possam ser auditados como chassis terapêutico ou como donor; não é shortlist nem comparação de qualidade.
- Método: GitHub CLI repository search por `therapist`, `digital therapist`, `psychotherapy`, `mental health chatbot` e consultas direcionadas a AI therapist/multi-session/longitudinal memory; depois inspeção de metadados, README e, para TherapistGPT, clone externo e leitura estática no pin indicado.
- Limite: busca textual do GitHub não é exaustiva. Resultados e descrição não provam capacidade, segurança, qualidade clínica ou manutenção.

## Novo projeto que merece auditoria completa

### TherapistGPT — `UNCLASSIFIED_PENDING_AUDIT`

- Repo: https://github.com/nizarmichaud/TherapistGPT
- Pin inspecionado: `c0c5ee8188c47b6206f58433aaf321a7c9617893` (HEAD observado na busca; commit de 2023-05-05)
- Licença: MIT, verificada no arquivo `LICENSE` presente no pin.
- Clone de pesquisa: realizado fora do Atento em diretório temporário; não foi copiado código para este repositório.
- Tipo possível: candidato a chassis terapêutico de pesquisa ou donor amplo; ainda não classificado como `THERAPEUTIC_BASE_CANDIDATE`.

**Sinais de capacidade encontrados no pin (inspeção estática, não execução):**

- aplicação web Django com páginas/chat e tarefa assíncrona via Celery/Redis;
- classe `Therapy` contém fluxo de conversa, escolha/inferência de abordagem, informações do usuário e uma anamnese que pode ser construída/atualizada;
- prompts e referências a CBT, DBT e psicodinâmica;
- o estado da conversa e parâmetros são serializados e transportados entre tarefas; o README descreve avaliação recorrente do progresso;
- o README declara explicitamente que é experimento de pesquisa, não produto polido, e recomenda testes/customização antes de uso real.

**Riscos/gaps estáticos observados (não executar com dados reais):**

- `therapy/tests.py` contém apenas o placeholder padrão do Django; nenhum teste de produto foi observado nesse arquivo;
- chamadas OpenAI diretas no módulo de domínio; provider não está atrás de Model Gateway;
- o objeto serializado por `get_parameters()` inclui `api_key`; o fluxo passa parâmetros/credencial à tarefa Celery e a view `download_data` devolve os parâmetros da sessão. A autorização e o tratamento seguro desses dados não foram estabelecidos;
- `check_task_status` recebe um task ID e consulta resultado sem vínculo de ownership visível na view inspecionada;
- settings do pin incluem `SECRET_KEY` fixa no código e `ALLOWED_HOSTS = ["*"]`; isso é blocker para adoção sem correção, não uma alegação de exploração executada;
- o estado longitudinal parece centrado na sessão Django e na anamnese serializada; persistência terapêutica por usuário, separação entre usuários, ciclo de vida, exclusão e recuperação não foram demonstrados;
- há um TODO de vector database no README, e o próprio README diz que gerenciamento de banco fica a cargo do integrador;
- não foi identificado subsistema independente de crise/safety nem avaliação clínica reproduzível no pin inspecionado;
- README e fontes indicam dependência do modelo/API OpenAI; provider replaceability e custo não foram medidos;
- atividade upstream observada é antiga (pin de 2023); saúde atual do projeto e suporte de dependências exigem verificação adicional.

**Classificação provisória:** a combinação de fluxo terapêutico e runtime próprio justifica auditoria mais profunda. Os gaps de segurança, credenciais, memória, safety e atualização podem significar grande mudança de superfície; esforço não foi medido. Não selecionar nem copiar código neste estágio.

## Outros resultados de triagem — sem admissão como chassis

| Projeto | Sinais da busca inicial | Disposição desta triagem |
|---|---|---|
| SafeSpace (`AIwithhassan/safespace-ai-therapist`) | README apresenta um companion de apoio emocional com ferramentas e escalonamento; repo pequeno, tutorial; licença não identificada pelos metadados consultados; sem continuidade longitudinal demonstrada na inspeção inicial. | Não classificado como base; reabrir apenas se uma auditoria de código demonstrar runtime terapêutico e continuidade relevantes. |
| Aura3.0 (`mendsalbert/ai-therapist-agent`) | README anuncia agente, crise e HIPAA, mas descreve blockchain/testnet e Zerepy; metadado não identificou licença; claims não foram verificados. | Não tratar badges/claims como evidência. Requer auditoria de código, licença, runtime e segurança antes de consideração. |
| Dr. Emma (`haider-nawaz/dr_emma`) | README diz hackathon, suporte com GPT-4o e CBT/DBT; licença não identificada; continuidade não demonstrada na triagem. | Protótipo de pesquisa/hackathon até prova em contrário; não admitido como base nesta triagem. |
| `neilgebhard/ai-therapist` | README descreve wellness/emotional support, chat web, autenticação e histórico; licença não identificada na busca. | Aplicação relacionada, mas adequação ao papel terapeuta, planejamento terapêutico, safety e continuidade longitudinal não estabelecidos. |
| `jsoslow2/AI-Therapist` | README chama o projeto de proof of concept com GPT-3 e recomenda chave própria; pin/termos e runtime não foram auditados em profundidade. | Protótipo; sem evidência suficiente para admiti-lo como base. |

Essas disposições são limites desta triagem, não afirmações de que os projetos nunca possam ser úteis como donors ou chassis após inspeção.

## Relação com a evidência existente

A auditoria de completude de 2026-09-29 classificou PsychAgent e OpenCouch como `THERAPEUTIC_BASE_CANDIDATE`, sem shortlist. TherapistGPT é uma nova entrada descoberta depois daquela auditoria e permanece `UNCLASSIFIED_PENDING_AUDIT`. A decisão posterior da ADR seleciona PsychAgent como base técnica de adaptação; a enumeração do universo continua incompleta e a qualificação de produto pendente.

## Próximo trabalho após a decisão da ADR

1. O alvo imediato é o spike isolado de **PsychAgent** no pin registrado pela ADR (`469f45ef468b968b3fccd1936d7e6a0a574e4c5c`), reutilizando a evidência upstream que já se transfere; não repetir benchmark completo sem delta material.
2. Investigar primeiro execução/reprodutibilidade, segurança/crise, privacidade/isolamento e pt-BR com ambiente e dados sintéticos; registrar blockers sem convertê-los em sucesso ou falha não observada.
3. Depois classificar TherapistGPT pelo mesmo contrato de equivalência e decidir se merece execução; comparar apenas contra OpenCouch/PsychAgent com escopo equivalente e medir esforço real.
4. Preservar a distinção entre base terapêutica, runtime comum NanoClaw, donor de mecanismo, modelo e benchmark.

Não houve execução do projeto, benchmark, teste de segurança dinâmico ou avaliação clínica nesta triagem. Nenhum Project Point foi ganho.
