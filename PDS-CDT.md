# Processo de Desenvolvimento de Software da CDT (PDS-CDT)

**UFCA Hub — Célula de Desenvolvimento Tecnológico** | Versão 0.4 | 18/12/2026  
**Situação:** proposta para validação da coordenação e das equipes.

## 1. Objetivo e princípios

Estabelecer um processo leve e repetível para todas as microequipes da CDT, compostas preferencialmente por dois ou três integrantes, desde a iniciação do projeto aprovado até a evolução do produto. A entrada informal de demandas, avaliação de viabilidade e priorização são definidas no MGI-CDT.

O PDS-CDT adapta Kanban (fluxo), Lean Startup (validação e aprendizado), práticas de Extreme Programming (XP) (qualidade e colaboração) e diretrizes da ISO/IEC 29110 (processos para entidades pequenas). Não é Scrum obrigatório, nem declaração de conformidade com a ISO. Todo projeto deve aplicar o mínimo comum abaixo; atividades adicionais dependem de sua complexidade e dos requisitos institucionais.

## 2. Ciclo de vida do produto

```mermaid
flowchart LR
    A[Iniciar] --> B[Descobrir]
    B --> C[Definir MVP]
    C --> D[Construir e validar]
    D --> E[Implantar]
    E --> F[Evoluir]
    F --> D
    D -. Aprendizado .-> B
```

| Etapa | Trabalho essencial | Evidência mínima |
|---|---|---|
| Iniciar | Alinhar demanda, equipe, objetivos e capacidade | DIP |
| Descobrir | Entender problema, usuários, processos e regras | Registro de descoberta |
| Definir MVP | Priorizar necessidades, validar fluxos e decidir arquitetura inicial proporcional | Backlog priorizado; protótipo e decisões quando necessários |
| Construir e validar | Executar ciclos quinzenais de entrega | Incremento demonstrável e testes |
| Implantar | Homologar, preparar operação e obter autorizações | Aceite e checklist de implantação |
| Evoluir | Monitorar uso, corrigir problemas e priorizar melhorias | Backlog atualizado e documentação operacional |

A evolução não exige repetir toda a iniciação. Retomar a descoberta quando surgirem novas necessidades. O MVP deve representar a menor entrega capaz de testar as hipóteses relevantes e gerar aprendizado.

## 3. Ciclo CDT — 14 dias

Todas as microequipes adotam o mesmo ciclo de acompanhamento, inclusive durante Discovery. Uma entrega pode ser uma funcionalidade, um protótipo validado ou uma evidência de aprendizado, conforme a fase do projeto.

```mermaid
flowchart LR
    A[Planejar] --> B[Executar]
    B --> C[Revisar e testar]
    C --> D[Demonstrar e validar]
    D --> E[Aprender]
    E --> A
    C -. Correções .-> B
```

| Momento | Atividade | Duração sugerida |
|---|---|---|
| Início do ciclo | Definir objetivo, priorizar e selecionar tarefas conforme capacidade | 20–30 min |
| Durante o ciclo | Executar, atualizar quadro, revisar e testar continuamente | Assíncrono / trabalho colaborativo |
| Meio do ciclo | Alinhar progresso e remover impedimentos | 15–20 min |
| Final do ciclo | Demonstrar entregas, registrar feedback, impedimentos e próximo passo | 20–30 min |
| A cada dois ciclos | Retrospectiva e escolha de uma melhoria do processo | 15 min |

A demonstração e o acompanhamento com a coordenação devem, quando possível, aproveitar a reunião geral quinzenal da CDT. O registro do ciclo fornece a síntese gerencial; não criar um relatório duplicado. O demandante ou seu representante valida as decisões de negócio, diretamente ou conforme intermediação acordada. Feedback pendente deve ser registrado, não presumido. Não há daily obrigatória. O planejamento pode mudar diante de novos fatos, sem perder a rastreabilidade.

## 4. Quadro de trabalho (Kanban)

```text
Backlog → A fazer → Em andamento → Revisão/testes → Concluído
```

- Backlog: ideias, funcionalidades, bugs e necessidades ainda não selecionadas.
- A fazer: itens priorizados e suficientemente compreendidos.
- Em andamento: trabalho iniciado.
- Revisão/testes: evidências de qualidade e ajustes antes da conclusão.
- Concluído: atende aos critérios de conclusão aplicáveis. A validação externa pendente deve aparecer explicitamente no item; se necessária ao aceite, o item não é concluído.

Bloqueios: sinalizar no item, registrar motivo e responsável pelo encaminhamento.
Limite inicial sugerido: no máximo um item ativo por integrante, contando revisão/testes, ou um único item compartilhado quando a equipe trabalhar junta. Priorizar concluir e desbloquear antes de iniciar novos itens.

Cada item deve conter: título, finalidade, critério de aceite, responsável e vínculo com código ou evidência, quando aplicável. Não exigir estimativas em pontos ou documentação extensa de tarefas simples.

## 5. Padrão mínimo de engenharia

- Organizar código e documentação em repositórios autorizados pela instituição; usar GitHub e GitHub Projects na organização central do Hub, sujeitos a autorização institucional.
- Manter a branch principal protegida quando o plano permitir; trabalhar em branches curtas (feat/, fix/, docs/) e integrar por Pull Request com pelo menos uma aprovação de outro integrante e Squash Merge. Sem proteção automática, conferir manualmente os mesmos requisitos antes do merge, registrar a limitação e não integrar diretamente na main.
- Adotar Conventional Commits. Executar build, lint, testes unitários e cobertura mínima de 80% por aplicação na CI, quando aplicáveis, conforme GQS-CDT; configurar checks obrigatórios quando o plano permitir e exigir sucesso (verificado manualmente se necessário) antes do merge. Testes de integração e E2E automatizados são opcionais.
- Aplicar arquitetura simples, adequada ao contexto; documentar decisões relevantes e instruções para executar o projeto.
- Escrever testes unitários para funcionalidades testáveis e validar manualmente os fluxos principais pertinentes; registrar evidência de validação para alterações que não envolvam código.
- Não armazenar senhas, tokens ou dados pessoais reais no código ou nos ambientes de teste sem autorização e controles apropriados.
- Considerar acessibilidade, segurança, controle de acesso, privacidade e manutenção desde o início.
- Separar desenvolvimento de produção; prever homologação adicional conforme necessidade e autorização. O líder técnico autoriza e conduz tecnicamente a publicação quando produto e ambiente têm autorização institucional prévia e plano de recuperação, inclusive backups e reversão quando aplicável.

**Pronto para iniciar (Definition of Ready):** necessidade compreendida, critério de aceite claro, prioridade e dependências conhecidas; se houver incerteza relevante, criar atividade de investigação.

**Concluído (Definition of Done):** critérios atendidos, revisão e validação funcional por colega, checks de CI e cobertura aplicáveis aprovados, documentação atualizada e evidência vinculada ao item, conforme checklist do GQS-CDT. Para entregas não técnicas, substituir PR/CI por revisão e evidência pertinente. Aceite institucional e implantação são marcos distintos.

## 6. Artefatos mínimos

| Artefato | Uso |
|---|---|
| DIP | Identidade, objetivos, escopo, equipe e responsabilidades |
| Registro de descoberta | Benchmarking, entrevistas, requisitos e regras de negócio essenciais |
| Backlog | Prioridades, critérios de aceite, tarefas, impedimentos e decisões |
| Repositório e README | Código, instruções, testes e documentação técnica |
| Registro de ciclo | Objetivo, entregas, feedback, pendências e próximos passos (pode estar no quadro) |
| Checklist de implantação/continuidade | Aceite, responsáveis operacionais, acessos, documentação e reversão |

Protótipos, diagramas, ADRs e planos específicos são incluídos quando agregam valor ou são exigidos. Não duplicar informações em documentos e ferramentas.

## 7. Aplicação inicial — Plataforma REMULT

Microequipe: Airlon Filho (líder técnico e de projeto), Felipe Neto e Leôncio, com cinco horas semanais por integrante. Capacidade nominal por ciclo: 30 horas-pessoa, incluindo pesquisa, reuniões, construção, testes e documentação.

Exemplo de primeiro ciclo: compreender os processos e validar o levantamento inicial dos laboratórios vinculados à REMULT em Juazeiro do Norte. A equipe seleciona tarefas de pesquisa documental, mapeamento e preparação de entrevistas; o professor Allysson intermedeia o contato com a REMULT. O resultado esperado é uma evidência revisada de descoberta, não código prematuro.

## 8. Melhoria do processo

A coordenação e as microequipes revisam o processo com base na experiência: entregas validadas, tempo de ciclo, bloqueios, qualidade e aprendizagem. Não usar quantidade de commits ou horas como medida isolada de desempenho. Testar uma melhoria por vez e revisar formalmente o PDS-CDT ao final de cada semestre.

**Documentos complementares:** MO-CDT, MGI-CDT, GPD-CDT, GQS-CDT. Consultar o README central para as versões vigentes da proposta.

**Referências:** [ISO/IEC 29110 — Entry Profile](https://www.iso.org/standard/85420.html); [Lean Startup](https://theleanstartup.com/principles); [Extreme Programming — Agile Alliance](https://agilealliance.org/glossary/xp/); Modelo Organizacional da CDT (MO-CDT); DIP da Plataforma REMULT.

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 0.3 | 17/12/2026 | Processo consolidado e alinhado aos padrões técnicos e de qualidade |
| 0.4 | 18/12/2026 | Harmonização da gestão, cadência e controles manuais de merge |
