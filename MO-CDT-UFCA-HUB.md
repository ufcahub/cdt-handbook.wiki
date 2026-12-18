# Modelo Organizacional da CDT (MO-CDT)

## Célula de Desenvolvimento Tecnológico — UFCA Hub

| Identificação | Informação |
|---|---|
| Instituição | Universidade Federal do Cariri (UFCA) |
| Projeto de extensão | Hub de Inovação da UFCA (UFCA Hub) |
| Unidade | Célula de Desenvolvimento Tecnológico (CDT) |
| Coordenação docente | Prof. Dr. Allysson Allex de Paula Araújo |
| Versão | 0.3 |
| Data | 18/12/2026 |
| Situação | Proposta para validação da coordenação |
| Abrangência | Projetos de desenvolvimento de software da CDT |
| Primeira aplicação proposta | Plataforma REMULT |

## 1. Finalidade

O Modelo Organizacional da CDT (MO-CDT) estabelece uma proposta de estrutura, papéis, autonomia, comunicação e responsabilidades para a Célula de Desenvolvimento Tecnológico do UFCA Hub.

A proposta combina a supervisão docente e a finalidade extensionista do Hub com uma organização de trabalho inspirada em startups de software: equipes pequenas, colaboração multidisciplinar, tomada de decisão próxima ao trabalho, validação com usuários e evolução incremental dos produtos.

O modelo não altera a estrutura administrativa da UFCA nem constitui uma empresa ou uma startup formal. As atribuições institucionais e autorizações continuam subordinadas às instâncias competentes. O MO-CDT define a organização e as responsabilidades; o MGI-CDT detalha a gestão interna e o portfólio; o PDS-CDT estabelece o ciclo de desenvolvimento e os artefatos; o GPD-CDT e o GQS-CDT estabelecem padrões técnicos e de qualidade. Esses documentos são complementares.

## 2. Objetivos

- Desenvolver soluções tecnológicas que atendam demandas reais da comunidade acadêmica e da sociedade.
- Proporcionar experiências práticas de Engenharia de Software e gestão de produtos aos integrantes.
- Permitir a execução de projetos sob supervisão docente, com responsabilidade compartilhada e autonomia operacional.
- Padronizar o mínimo necessário de organização sem criar burocracia incompatível com a dedicação dos estudantes.
- Preservar conhecimento, documentação e continuidade dos produtos entre semestres.
- Possibilitar a evolução da célula e a incorporação de novos integrantes e projetos.

## 3. Fundamentação e princípios

| Referência | Aplicação no modelo |
|---|---|
| ISO/IEC 29110 | Inspiração para processos proporcionais à capacidade de entidades e projetos pequenos |
| Equipes ágeis autogerenciáveis | Autonomia na organização do trabalho e colaboração entre papéis |
| Lean Startup | Hipóteses, experimentação, MVP e aprendizado validado, adaptados ao valor institucional e extensionista |
| Kanban | Transparência do trabalho, priorização e controle do trabalho em andamento |
| Extreme Programming (XP) | Programação em dupla, revisão contínua, testes e colaboração |
| Software startup engineering | Compreensão das restrições de recursos, da incerteza e da necessidade de adaptação |

A expressão **microequipe ágil de desenvolvimento** é uma denominação organizacional interna proposta para a CDT, inspirada nessas referências. Não corresponde a um framework formal que prescreva equipes de dois ou três membros. A ISO/IEC 29110 orienta entidades e projetos pequenos e não impõe essa composição; sua utilização como referência não implica certificação ou declaração de conformidade.

### 3.1 Princípios organizacionais

1. Valor institucional e social: priorizar necessidades reais, resultados úteis e impacto extensionista.
2. Autonomia com responsabilidade: decidir localmente dentro dos limites acordados e tornar decisões transparentes.
3. Propriedade coletiva: o conhecimento e a responsabilidade pelo produto não pertencem apenas a um integrante.
4. Especialização flexível: reconhecer competências individuais sem criar silos permanentes.
5. Qualidade desde a concepção: segurança, acessibilidade, privacidade, testes e documentação integram o trabalho.
6. Aprendizado contínuo: usar feedback e revisão de práticas para desenvolver o produto e os participantes.
7. Sustentabilidade: respeitar a carga horária acordada e evitar dependência de dedicação informal excessiva.

## 4. Estrutura organizacional

```mermaid
flowchart TD
    A["UFCA Hub — Coordenação"] --> B["CDT"]
    B --- M["Mentores"]
    B --> C["Microequipe 1"]
    B --> D["Microequipe 2"]
    B --> E["Microequipe N"]
    M -. apoio .-> C
    M -. apoio .-> D
    M -. apoio .-> E
```

A coordenação do UFCA Hub e, consequentemente, da CDT é atribuída ao professor Allysson. Não se propõe uma coordenação gerencial adicional para cada grupo. As microequipes são unidades operacionais da célula, não órgãos administrativos autônomos. A mentoria é transversal e colaborativa: os mentores são estudantes mais experientes que podem integrar as próprias microequipes, sem constituir um nível hierárquico intermediário.

As microequipes podem assumir um produto, um projeto ou uma frente de trabalho delimitada, desde que tenham objetivo próprio e responsabilidade clara por suas entregas. Projetos que demandem mais pessoas podem reunir microequipes em torno de um objetivo e backlog compartilhados.

Inicialmente a CDT contará, para a Plataforma REMULT, com uma única microequipe de três integrantes. As outras equipes do diagrama representam possibilidades de expansão, e não equipes já existentes.

## 5. Papéis e responsabilidades

### 5.1 Coordenação docente

- Responsabilizar-se pelo acompanhamento da CDT dentro do UFCA Hub.
- Articular as demandas com os gestores, parceiros e demais instâncias da UFCA.
- Orientar os objetivos extensionistas e supervisionar a distribuição de projetos.
- Apoiar a resolução de impedimentos institucionais e acompanhar os resultados.
- Encaminhar decisões e autorizações que dependam de autoridades institucionais.

### 5.2 Liderança de projeto (Project Lead)

- Facilitar a organização das atividades e o planejamento conforme a capacidade da equipe.
- Acompanhar o backlog, os riscos, as dependências, o prazo e as entregas.
- Consolidar informações para a coordenação e registrar decisões.
- Garantir que o trabalho tenha objetivos e critérios de aceite compreensíveis.
- Facilitar acordos entre os integrantes, sem centralizar todas as decisões.

A liderança do projeto não substitui o responsável institucional por validar necessidades e aceitar entregas.

### 5.3 Liderança técnica (Tech Lead)

- Facilitar decisões arquiteturais e técnicas, mantendo coerência com os padrões da CDT.
- Orientar boas práticas, revisão de código, qualidade e segurança.
- Apoiar a equipe na resolução de problemas técnicos e na formação de novos integrantes.
- Identificar riscos técnicos e promover documentação das decisões relevantes.
- Contribuir para implementação quando necessário, evitando se tornar o único conhecedor dos sistemas.

### 5.4 Integrantes da microequipe

- Participar do levantamento de necessidades, planejamento e validação de soluções.
- Projetar, implementar, testar, revisar e documentar entregas.
- Colaborar nas decisões e comunicar impedimentos.
- Compartilhar conhecimento e manter o trabalho rastreável.
- Respeitar os padrões da célula e os compromissos assumidos dentro da disponibilidade acordada.

### 5.5 Referência de produto e demandante

O responsável pela visão e validação do produto deve ser identificado na organização demandante ou acordado com ela. São suas atribuições propostas:

- Esclarecer objetivos, necessidades e prioridades.
- Validar hipóteses e critérios de aceite de funcionalidades.
- Viabilizar acesso aos usuários e às informações necessárias.
- Participar da homologação conforme a competência institucional.


### 5.6 Acúmulo e flexibilidade de papéis

Os papéis representam responsabilidades, não cargos exclusivos, permanentes ou níveis hierárquicos adicionais. Em duplas ou trios, um integrante pode exercer simultaneamente a liderança de projeto, a liderança técnica e atividades de desenvolvimento ou mentoria. Especialidades como UX/UI, front-end, back-end, QA e DevOps podem ser atribuídas de forma flexível. A qualidade permanece responsabilidade coletiva. As lideranças e atribuições podem mudar conforme o projeto e a disponibilidade, com atualização dos registros e alinhamento com a coordenação. Não é necessário reproduzir esses papéis como cargos fixos no Discord.

### 5.7 Mentores

- Apoiar a formação de integrantes menos experientes e facilitar sua adaptação à metodologia.
- Orientar atividades técnicas, revisões e a resolução de dificuldades quando necessário.
- Compartilhar conhecimento entre projetos e contribuir para a melhoria das práticas.
- Participar normalmente das microequipes, respeitando a disponibilidade acordada.

A mentoria não substitui as responsabilidades da liderança de cada projeto nem confere automaticamente autoridade gerencial ou permissões administrativas. O apoio deve estimular a autonomia dos integrantes, sem concentrar todas as decisões ou revisões nos mentores.

## 6. Formação e gestão das microequipes

### 6.1 Composição

- Tamanho preferencial: dois ou três integrantes.
- Competências complementares, considerando conhecimento técnico, experiência, interesses formativos e disponibilidade.
- Uma liderança de referência para cada projeto, designada pela coordenação considerando competências e ouvindo os integrantes.
- Objetivo do projeto, demandante, capacidade e forma de comunicação registrados no DIP.

| Formato | Organização sugerida |
|---|---|
| Dupla | Duas pessoas com responsabilidade compartilhada; alternância de programação em dupla e trabalho independente com revisão |
| Trio | Três pessoas com especialidades complementares; divisão flexível de tarefas, revisão cruzada e sessões conjuntas |

Uma dupla ou trio não é obrigado a manter todas as tarefas em colaboração síncrona. A escolha entre trabalho individual, em dupla ou em conjunto depende da complexidade, do aprendizado e da capacidade efetiva.

### 6.2 Alocação e capacidade

Cada projeto registra a disponibilidade semanal declarada e acordada dos integrantes. Preferencialmente, cada microequipe terá um projeto principal, admitindo apoio pontual a outros; exceções podem ser definidas pela coordenação conforme a capacidade e a natureza do trabalho. A capacidade inclui reuniões, pesquisa, planejamento, testes, documentação, mentoria e manutenção. Não se exige controle minucioso de horas.

Demandas da comunidade acadêmica, parceiros externos e integrantes do Hub são inicialmente encaminhadas de forma informal ao professor responsável. A coordenação avalia viabilidade, prioridade e capacidade, conforme o MGI-CDT. Favorecer a conclusão do trabalho já iniciado. O planejamento tem horizonte semestral, com marcos e entregas incrementais revisáveis.

## 7. Autonomia, governança e tomada de decisão

| Decisão | Quem conduz / decide |
|---|---|
| Viabilidade, seleção, prioridade, início, pausa e retomada de projetos | Coordenação docente, conforme MGI-CDT |
| Formação das equipes e designação das lideranças | Coordenação docente, ouvindo os integrantes |
| Objetivos e prioridades de negócio | Demandante/ referência de produto, com alinhamento da coordenação |
| Organização das atividades e divisão de tarefas | Microequipe, facilitada pelo líder de projeto |
| Implementação e escolhas técnicas dentro dos padrões | Microequipe, com apoio e orientação do líder técnico |
| Mudanças relevantes de arquitetura ou padrões compartilhados | Líder técnico e microequipe; avaliar impacto na CDT e registrar decisão |
| Mudanças relevantes de escopo ou prazo | Líder de projeto leva proposta ao demandante e à coordenação |
| Aceite funcional | Responsável institucional indicado pelo demandante, conforme competência |
| Publicação oficial, acesso a dados e infraestrutura de produção | Instâncias institucionais competentes, consultando DTI quando aplicável |
| Autorização e condução técnica do deploy | Líder técnico, após autorizações institucionais e validações aplicáveis |
| Revisão do modelo organizacional | Coordenação docente com contribuição dos integrantes |

Para decisões locais, buscar consenso técnico. Quando não houver acordo, a liderança correspondente facilita a decisão, registra a justificativa e, se necessário, encaminha o tema à coordenação. Impedimentos de autorização, segurança, privacidade ou dependência institucional devem ser comunicados assim que identificados, sem assumir permissões não concedidas.

## 8. Comunicação e acompanhamento

A rotina deve ser leve, preferencialmente assíncrona e proporcional à carga horária. Todas as microequipes aplicam o ciclo de acompanhamento de 14 dias do PDS-CDT, inclusive durante o Discovery.

| Atividade | Frequência | Formato |
|---|---|---|
| Planejamento da microequipe | Início do ciclo | Objetivo e atividades conforme capacidade |
| Alinhamento da microequipe | Meio do ciclo / conforme necessidade | Progresso e impedimentos |
| Atualização do quadro | À medida que o trabalho mudar | Assíncrona |
| Registro de acompanhamento | Quinzenal | Síntese do registro de ciclo, preparada pela liderança |
| Reunião geral da CDT com a coordenação | Quinzenal | Acompanhar projetos, demonstrar entregas, compartilhar dificuldades e alinhar decisões |
| Retrospectiva | A cada dois ciclos | Escolher melhorias do processo |
| Mentoria e revisão coletiva | Sob demanda | Dentro da carga horária acordada |

Sempre que possível, a reunião geral aproveita a demonstração e o check-in com a coordenação previstos no PDS-CDT. O relatório quinzenal reutiliza o registro de ciclo ou dados equivalentes do GitHub; não exige uma segunda prestação de contas. Não há reuniões diárias obrigatórias. A duração dos encontros deve ser ajustada à capacidade e ao número de equipes.

### 8.1 Canais e registros

- **Discord:** canal de comunicação da CDT dentro do servidor geral do UFCA Hub, com categorias compartilhadas e canais de projeto restritos às pessoas autorizadas.
- **GitHub:** organização central do UFCA Hub, já existente; referência oficial de código, documentação, issues, boards e histórico de decisões de trabalho, observadas as autorizações institucionais.
- **GitHub Projects:** quadro de cada projeto e portfólio central da CDT, conforme o MGI-CDT.
- Decisões relevantes discutidas no Discord devem ser registradas na issue ou no documento correspondente, sem exigir atas de toda conversa.
- O contato com demandantes e a validação seguem os acordos específicos de cada projeto.

## 9. Integração entre projetos e continuidade

As microequipes manterão autonomia em seu trabalho, mas compartilharão práticas, componentes reutilizáveis quando apropriado, conhecimento técnico e mecanismos de apoio.

- Padrões mínimos comuns de versionamento, qualidade, segurança, documentação e revisão de código.
- Revisões cruzadas entre microequipes, quando houver disponibilidade e autorização.
- Repositórios, acessos e contas de serviço sob gestão institucional adequada, sem dependência exclusiva de contas pessoais.
- Documentação de arquitetura, instalação, operação, regras de negócio e pendências atualizada.
- Entrada de integrantes por onboarding no Discord, futuramente apoiado pelo CDT Bot: cadastro mínimo, apresentação da metodologia, aprovação humana, acesso autorizado, contexto do produto e primeira atividade acompanhada quando pertinente.
- Saída ou mudança de integrantes: transferência de conhecimento, revisão e revogação de acessos desnecessários, atualização de responsáveis e registros.
- Ao final do semestre: demonstrar o produto, registrar o estado das entregas e do backlog, riscos, decisões e plano de continuidade.

A manutenção é organizada pela CDT conforme prioridade, capacidade e responsabilidades institucionais acordadas; não se exige permanência indefinida da equipe original. A CDT não assume automaticamente compromisso de atendimento permanente ou disponibilidade fora da carga horária.

A infraestrutura futura será centralizada e compartilhada, com isolamento dos serviços de cada projeto e responsabilidade operacional da respectiva liderança. A célula ainda não possui hospedagem própria definida; ambientes provisórios devem atender às autorizações e restrições institucionais.

## 10. Formação extensionista e avaliação do modelo

A avaliação combina resultados do produto e aprendizagem da equipe. Indicadores iniciais propostos, sem metas rígidas até que haja linha de base:

| Dimensão | Indicadores sugeridos |
|---|---|
| Valor do produto | Entregas validadas, feedback dos usuários e problemas resolvidos |
| Fluxo | Itens concluídos, tempo de ciclo e impedimentos recorrentes |
| Qualidade | Defeitos encontrados, cobertura de revisão e evidências de testes relevantes |
| Colaboração | Compartilhamento de conhecimento e participação em atividades coletivas |
| Continuidade | Documentação atualizada, transferência de responsabilidades e riscos de dependência |
| Formação | Competências desenvolvidas, mentoria e reflexão sobre as práticas |

Esses indicadores servem para aprendizado e melhoria do sistema de trabalho; não devem ser usados isoladamente para ranquear estudantes por quantidade de commits, linhas de código ou tarefas. Ao final do semestre, realizar avaliação qualitativa da participação, considerando colaboração, responsabilidade, evolução técnica e contribuição ao projeto, sem etapa obrigatória de feedback individual, conforme o MGI-CDT. A metodologia é revisada formalmente ao final de cada semestre, com possibilidade de ajustes pontuais e propostas de melhoria por qualquer integrante.

## 11. Primeira aplicação: Plataforma REMULT

Conforme o DIP da Plataforma REMULT, a primeira aplicação proposta tem a seguinte composição:

| Papel / integrante | Responsabilidade | Dedicação |
|---|---|---:|
| Prof. Dr. Allysson Allex de Paula Araújo | Coordenação docente e intermediação com a REMULT | Não computada na capacidade da microequipe |
| Airlon Filho | Liderança técnica e de projeto; contribuição ao desenvolvimento | 5 h/semana |
| Felipe Neto | Desenvolvimento e colaboração nas etapas do produto | 5 h/semana |
| Leôncio | Desenvolvimento e colaboração nas etapas do produto | 5 h/semana |
| **Total da microequipe** | | **15 horas-pessoa/semana** |

- Origem da demanda: iniciativa conjunta da REMULT e do UFCA Hub.
- Finalidade: plataforma oficial de apoio à gestão de laboratórios multiusuários da UFCA.
- Piloto: laboratórios vinculados à REMULT no campus Juazeiro do Norte.
- Horizonte inicial: um semestre letivo, com evolução contínua pela CDT.
- Relacionamento com a REMULT: intermediado pelo professor Allysson.
- Responsável institucional pela visão, prioridades e aceite: a identificar com a REMULT.

O DIP permanece como documento de referência específico do projeto. Esse exemplo não estabelece os nomes, a disponibilidade ou a composição obrigatória das futuras microequipes.

## 12. Aprovação e implantação do modelo

- [ ] Validar a estrutura e os papéis com o professor Allysson.
- [ ] Apresentar a proposta aos integrantes da CDT e colher contribuições.
- [x] Definir a cadência inicial e os canais de comunicação na proposta.
- [x] Elaborar os documentos complementares (PDS-CDT, GPD-CDT, GQS-CDT, MGI-CDT).
- [ ] Harmonizar e validar o conjunto documental e os modelos operacionais com a coordenação.
- [ ] Configurar a organização GitHub existente e os canais do Discord.
- [ ] Aplicar o modelo no projeto REMULT e acompanhar seus resultados.
- [ ] Revisar formalmente o modelo ao final do semestre, com ajustes pontuais quando necessários.

Este documento é uma proposta organizacional, sem aprovação institucional presumida. As alterações serão registradas no histórico de versões. A sua validação não dispensa as aprovações exigidas para cada projeto ou publicação de produto.

## 13. Documentos complementares

| Documento | Finalidade |
|---|---|
| MGI-CDT | Entrada de demandas, portfólio, pessoas, acompanhamento e continuidade |
| PDS-CDT | Ciclo de desenvolvimento de 14 dias e artefatos essenciais |
| GPD-CDT | Padrões de desenvolvimento, Git, repositórios, CI e ambientes |
| GQS-CDT | Critérios de qualidade, testes, revisão e conclusão |
| CDT-MODELOS | Modelos reutilizáveis dos artefatos dos projetos |
| DIP-REMULT-UFCA | Iniciação do projeto-piloto REMULT |

Essas referências não representam aprovação institucional. Consultar o README central para as versões vigentes da proposta; as referências nominais evitam divergência quando um guia é revisado.

## 14. Referências

- ISO/IEC. ISO/IEC 29110-1-1:2024 — Lifecycle profiles for very small entities (VSEs) — Part 1-1: Overview. https://www.iso.org/standard/85337.html
- ISO/IEC. ISO/IEC 29110-5-1-1:2025 — Software engineering guidelines for the generic Entry profile. https://www.iso.org/standard/85420.html
- HODA, R.; NOBLE, J.; MARSHALL, S. Self-Organizing Roles on Agile Software Development Teams. IEEE Transactions on Software Engineering, 39(3), 422–444, 2013. https://doi.org/10.1109/TSE.2012.30
- PATERNOSTER, N. et al. Software development in startup companies: A systematic mapping study. Information and Software Technology, 56(10), 1200–1218, 2014. https://doi.org/10.1016/j.infsof.2014.04.014
- HANNAY, J. E. et al. The effectiveness of pair programming: A meta-analysis. Information and Software Technology, 51(7), 1110–1122, 2009. https://doi.org/10.1016/j.infsof.2009.02.001
- RIES, E. The Lean Startup. 2011. https://theleanstartup.com/principles
- Agile Alliance. Extreme Programming (XP). https://agilealliance.org/glossary/xp/
- Agile Alliance. Mob Programming. https://agilealliance.org/glossary/mob-programming/
- UFCA Hub/CDT. Documento de Iniciação do Projeto — Plataforma REMULT, versão 1.0, 17/12/2026.

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 0.1 | 17/12/2026 | Proposta inicial de estrutura, papéis, autonomia, governança e aplicação no projeto REMULT |
| 0.2 | 18/12/2026 | Integração do MGI-CDT; mentoria flexível, governança, cadência quinzenal, GitHub, Discord, onboarding, offboarding e continuidade |
| 0.3 | 18/12/2026 | Revisão editorial das referências e harmonização do conjunto documental |
