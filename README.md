# Sistema Multiagente de Gestão e Estratégia Acadêmica

Plataforma baseada em arquitetura multiagente para organização acadêmica automatizada, análise de desempenho escolar, priorização de estudos e planejamento de carreira científica (iniciação científica, mestrado e doutorado).

---

## Visão Geral

O sistema integra dados históricos (histórico escolar, currículos, ementas) e dados dinâmicos do semestre letivo (datas de provas, entregas, notas parciais e atividades extracurriculares) para gerar diagnósticos contínuos, planos de estudo priorizados matematicamente e alertas automatizados via e-mail ou mensageria.

### Principais Funcionalidades

- **Ingestão e Estruturação de Documentos:** Extração automática de dados a partir de históricos escolares (PDF), currículos (Lattes ou PDF padrão) e planos de ensino.
- **Diagnóstico de Situação Acadêmica:** Cálculo automático de Coeficiente de Rendimento (CR), carga horária integralizada, disciplinas pendentes e análise de risco de reprovação.
- **Planejamento de Objetivos de Longo Prazo:** Mapeamento de lacunas (gap analysis) entre o perfil atual do estudante e metas definidas, como elevação de CR ou ingresso em programas de pós-graduação stricto sensu.
- **Motor de Priorização de Estudos:** Ranqueamento diário e semanal de disciplinas com justificativa baseada em prazos, pesos avaliativos, distância para a nota de corte e relevância da disciplina para a área de pesquisa pretendida.
- **Gestão de Atividades Extracurriculares:** Monitoramento de iniciação científica, projetos de extensão, monitorias, cursos complementares e produções bibliográficas para equilibrar a carga horária com as disciplinas regulares.
- **Sistema de Notificações e Feedback Loop:** Envio proativo de relatórios semanais por e-mail e lembretes críticos via WhatsApp/Telegram, com recalibragem automática do cronograma conforme o cumprimento das metas.

---

## Arquitetura Multiagente

O fluxo de decisão é coordenado por um **Agente Orquestrador** (implementado via grafo de estados), que aciona agentes especialistas sob demanda ou por meio de gatilhos agendados:

1. **Agente de Ingestão e Perfil**
   - **Entrada:** Arquivos PDF (histórico escolar, currículo, ementas).
   - **Processamento:** Parsing estruturado e normalização de entidades acadêmicas.
   - **Saída:** Perfil consolidado em formato estruturado (JSON/SQL) e indexação vetorial de documentos.

2. **Agente Estrategista (Carreira e Pós-Graduação)**
   - **Entrada:** Perfil consolidado e metas do usuário (ex.: meta de CR, linha de pesquisa para mestrado/doutorado).
   - **Processamento:** Avaliação comparativa entre o histórico atual e os requisitos típicos de editais de pós-graduação.
   - **Saída:** Plano de ação semestral e recomendações de fortalecimento curricular.

3. **Agente de Priorização e Estudos**
   - **Entrada:** Calendário de avaliações, pesos de notas, notas já obtidas e histórico de desempenho.
   - **Processamento:** Execução de algoritmo determinístico de pontuação (urgência x impacto no CR x relevância) combinada com síntese explicativa.
   - **Saída:** Lista priorizada de estudos com justificativa técnica e metas diárias.

4. **Agente de Extracurriculares**
   - **Entrada:** Registros de iniciação científica, cursos, eventos e prazos de entregas acadêmicas.
   - **Processamento:** Análise de sobrecarga e conflitos de agenda entre pesquisa e graduação.
   - **Saída:** Recomendações de redistribuição de esforço em períodos críticos (semanas de prova).

5. **Agente de Feedback e Mensageria**
   - **Entrada:** Diagnósticos e alertas gerados pelos demais agentes.
   - **Processamento:** Formatação adequada ao canal de destino (relatório analítico para e-mail; mensagem objetiva para mensageria instantânea).
   - **Saída:** Disparos automatizados e coleta de feedback do estudante sobre o cumprimento das tarefas.

---

## Lógica de Priorização

Para evitar imprecisões aritméticas em modelos de linguagem, o cálculo de prioridade é executado por um módulo determinístico antes da interpretação semântica pelo agente:

$$S_i = w_1 \cdot U(d_i) + w_2 \cdot P_i + w_3 \cdot \Delta N_i + w_4 \cdot R_i$$

Onde:
- $S_i$: Índice de prioridade da disciplina $i$.
- $U(d_i)$: Fator de urgência inversamente proporcional aos dias restantes ($d_i$) até a próxima avaliação.
- $P_i$: Peso percentual da avaliação na média final da disciplina.
- $\Delta N_i$: Diferença entre a nota necessária para atingir a meta (aprovação ou meta de CR) e o desempenho atual.
- $R_i$: Fator de relevância da disciplina para o objetivo de longo prazo definido pelo estudante.
- $w_1, w_2, w_3, w_4$: Pesos configuráveis do modelo de decisão.

---

## Stack Tecnológica Sugerida

- **Linguagem Base:** Python 3.11+
- **Orquestração de Agentes:** LangGraph ou CrewAI
- **Backend / API:** FastAPI
- **Persistência Relacional:** PostgreSQL (notas, prazos, metas, histórico de notificações)
- **Persistência Vetorial:** Qdrant ou ChromaDB (ementas, artigos, currículos, histórico de feedbacks)
- **Processamento de Documentos:** PyMuPDF / PDFPlumber + extração estruturada via LLM
- **Agendamento de Tarefas:** Celery com Redis ou APScheduler
- **Integrações de Saída:** Resend / SMTP (e-mail) e Evolution API / Twilio (WhatsApp)

---

## Roadmap de Desenvolvimento

### Fase 1: Núcleo de Dados e MVP Analítico
- [ ] Modelagem do banco de dados relacional para disciplinas, avaliações, metas e atividades extracurriculares.
- [ ] Pipeline de leitura e extração estruturada de histórico escolar e currículo em PDF.
- [ ] Implementação do motor determinístico de cálculo de CR e índice de priorização.
- [ ] Criação do fluxo inicial com Agente de Perfil, Agente Estrategista e Agente de Priorização.

### Fase 2: Automação e Canais de Comunicação
- [ ] Configuração de rotinas agendadas (resumo semanal e verificação diária de prazos).
- [ ] Integração com serviço de envio de e-mails para relatórios detalhados.
- [ ] Integração com API de WhatsApp ou Telegram para lembretes curtos e alertas críticos.

### Fase 3: Memória Contínua e Ciclo de Feedback
- [ ] Implementação de banco vetorial para consulta semântica de ementas e histórico de recomendações.
- [ ] Mecanismo de resposta rápida do usuário (confirmação de metas concluídas) com recálculo automático da rota de estudos.
- [ ] Painel de acompanhamento de evolução de CR e indicadores de prontidão para pós-graduação.

---

## Estrutura de Diretórios Planejada

```text
├── app/
│   ├── agents/          # Definição dos agentes, prompts e grafos de orquestração
│   ├── core/            # Configurações, segurança e variáveis de ambiente
│   ├── db/              # Modelos ORM, migrations e conexão vetorial
│   ├── services/        # Motor matemático de priorização, parsers de PDF e mensageria
│   └── api/             # Endpoints REST para upload de arquivos e gestão de metas
├── tests/               # Testes unitários do motor de cálculo e fluxos de agentes
├── docker-compose.yml   # Orquestração de API, PostgreSQL, Redis e banco vetorial
└── README.md
```
