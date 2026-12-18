# Guia de Padrões de Desenvolvimento da CDT (GPD-CDT)

**UFCA Hub — Célula de Desenvolvimento Tecnológico** | Versão 1.2 | 18/12/2026  
**Situação:** versão consolidada a partir das decisões da equipe, pendente de validação da coordenação.

## 1. Finalidade

Estabelecer padrões comuns de desenvolvimento para as microequipes da CDT. Este guia complementa o MO-CDT e o PDS-CDT, preservando a autonomia das equipes e evitando exigências desproporcionais à sua capacidade.

## 2. Organização e tecnologias

| Item | Padrão |
|---|---|
| Gestão de trabalho | GitHub Projects |
| Organização | Organização central do UFCA Hub no GitHub |
| Repositórios | Front-end e back-end separados; documentação conforme necessidade |
| Visibilidade | Privada por padrão; publicação somente mediante autorização |
| Stack de referência | Angular, NestJS e PostgreSQL |
| Infraestrutura | Docker obrigatório quando tecnicamente aplicável |
| Ambientes | Desenvolvimento e produção |
| Idiomas | Código e branches em inglês; commits, issues e documentação em português |

A stack é recomendada, não obrigatória. Exceções devem ter justificativa técnica, registrada no README ou em uma decisão arquitetural. Repositórios públicos dependem de autorização e não devem expor dados sensíveis, segredos ou materiais restritos.

Exemplo de nomenclatura: `remult-frontend`, `remult-backend`, `remult-docs`. Utilizar nomes descritivos em minúsculas, com hífens.

README mínimo: finalidade, pré-requisitos, configuração local, variáveis de ambiente (sem segredos), comandos de execução, build e lint, e orientações para testes existentes. Documentação adicional é criada conforme necessidade.

## 3. GitHub Projects e Issues

O quadro padrão segue o PDS-CDT: Backlog → To Do → In Progress → Review & Testing → Done. Cada ciclo tem um objetivo verificável.

A unidade de trabalho é uma issue de tarefa ou bug; não são exigidos épicos, histórias formais, pontos, horas ou tamanhos estimados. Projetos podem adotar agrupamentos quando úteis.

Conteúdo mínimo de uma issue: título, objetivo ou problema, critério de aceite, responsável e evidência vinculada quando aplicável. Bugs devem indicar comportamento esperado e observado e, quando possível, como reproduzir. Templates não são obrigatórios.

Selecionar atividades conforme capacidade, priorizar as de maior valor e dividir tarefas grandes. Sinalizar impedimentos e evitar excesso de trabalho simultâneo.

## 4. Versionamento — GitHub Flow

A branch principal `main` deve permanecer estável e protegida quando o plano permitir. Se a proteção ou os checks obrigatórios não puderem ser impostos pela plataforma, registrar a limitação e conferir manualmente a aprovação e o sucesso da CI antes do merge. Os requisitos não são dispensados. Não criar branch `develop` por padrão, nem integrar diretamente na `main`.

Fluxo:
1. Selecionar uma issue.
2. Atualizar a branch `main` local.
3. Criar uma branch curta a partir dela.
4. Desenvolver e validar localmente.
5. Abrir Pull Request para `main`, vinculado à issue.
6. Obter aprovação de outro integrante e sucesso dos checks obrigatórios.
7. Realizar merge e excluir a branch de trabalho; atualizar o quadro conforme os critérios de conclusão.

Exemplos de branches em inglês:

- `feat/24-laboratory-registration`
- `fix/31-invalid-email`
- `docs/42-update-readme`
- `refactor/50-user-service`
- `chore/update-dependencies`

O número da issue é recomendado quando houver vínculo; não é exigido para toda pequena alteração.

## 5. Conventional Commits

Formato: `tipo(escopo opcional): descrição`. Os tipos padronizados permanecem em inglês; a descrição deve ser em português, objetiva e informativa.

| Tipo | Uso |
|---|---|
| feat | Nova funcionalidade |
| fix | Correção de problema |
| docs | Documentação |
| refactor | Refatoração sem alteração intencional de comportamento |
| test | Testes |
| chore | Tarefas de manutenção e configuração |
| ci | Alterações de integração contínua |
| style | Ajustes de formatação do código |
| perf | Melhoria de desempenho |

Exemplos:
```text
feat(laboratories): adicionar cadastro de laboratório
fix(auth): corrigir validação de e-mail
docs: atualizar instruções de execução
ci: adicionar verificação de lint
```

Mudança incompatível deve ser sinalizada conforme Conventional Commits, por exemplo, com `!` ou rodapé `BREAKING CHANGE:`.

## 6. Pull Requests e merge

Todo PR deve ter título claro, resumo da mudança, vínculo com a issue quando existente e evidências de validação pertinentes. Não é necessário criar template obrigatório. Um PR deve representar uma alteração lógica e ser pequeno o suficiente para revisão.

Antes da integração:
- Pelo menos uma aprovação de outro integrante; o líder técnico não precisa aprovar todos os PRs.
- Build, lint, testes unitários e cobertura mínima de 80% aprovados pela CI, quando aplicáveis ao conteúdo.
- Conversas relevantes e problemas identificados resolvidos.
- Critérios de aceite e validações aplicáveis conferidos.

**Padrão: Squash Merge.** Combinar os commits de um PR em um único commit na main, com mensagem Conventional Commits em português e, quando útil, referência do PR. Isso simplifica o histórico, porém não conserva cada commit intermediário como commit individual da main. Habilitar somente Squash Merge e exclusão da branch após merge, conforme recursos disponíveis do plano GitHub.

A aprovação de código não substitui validação funcional pelo demandante quando necessária. Não ignorar os checks ou regras de proteção apenas para acelerar entregas.

## 7. Qualidade e CI

O mínimo obrigatório de automação é **build, lint, testes unitários e cobertura mínima de 80%**, com GitHub Actions como opção padrão e sucesso dos checks necessário ao merge, com imposição automática quando disponível. A cobertura é verificada separadamente no front-end e no back-end, considerando código testável e exclusões justificadas. Repositórios documentais aplicam somente verificações pertinentes.

Testes de integração e E2E automatizados são opcionais. Validação manual dos fluxos principais pertinentes é obrigatória. Ferramentas de análise de qualidade (como SonarQube ou SonarCloud) são decisões de cada projeto. Utilizar ESLint e Prettier em projetos JavaScript/TypeScript, ou equivalentes em outras linguagens.

A Definition of Done e os critérios detalhados de qualidade, segurança, cobertura e revisão constam do GQS-CDT.

## 8. Ambiente e entrega

A configuração local deve ser reproduzível por Docker quando tecnicamente aplicável. Manter instruções de execução, amostra de variáveis em `.env.example` (quando houver) e segredos fora do Git. Dependências, versões e comandos devem estar documentados.

São previstos dois ambientes: desenvolvimento e produção. Quando uma validação separada for necessária, usar um ambiente temporário/autorizado ou instituir homologação mediante necessidade justificada.

O líder técnico autoriza e conduz tecnicamente o deploy, preferencialmente por pipeline GitHub Actions, quando produto e ambiente possuem autorização institucional, aceite funcional quando necessário e condições de operação acordadas. Merge na main não significa implantação automática. Registrar versões e possuir procedimento de recuperação/reversão quando aplicável.

## 9. Inteligência artificial

O uso de IA é permitido e incentivado para aprendizado, investigação, documentos, código e testes, com responsabilidade humana.

- Revisar, compreender e validar o código ou conteúdo gerado.
- Não enviar credenciais, dados pessoais ou conteúdo institucional restrito para ferramentas não autorizadas.
- Verificar dependências, segurança, licenças e possíveis erros.
- O autor do PR continua responsável pela qualidade da entrega.
- Utilizar as ferramentas de acordo com políticas institucionais.

## 10. Adoção e manutenção

Ao iniciar projeto, cadastrar repositórios na organização autorizada, definir visibilidade, criar quadro, configurar branch principal e CI, documentar execução e registrar exceções necessárias. A coordenação e as equipes revisam este guia ao final de cada semestre, permitindo ajustes pontuais.

**Alinhamento com PDS-CDT, GQS-CDT:** build, lint, testes unitários e cobertura mínima devem ser aprovados antes do merge, quando aplicáveis, independentemente de imposição automática pelo plano. Desenvolvimento e produção são ambientes padrão; homologação adicional conforme necessidade.

**Referências:** [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow); [Métodos de merge](https://docs.github.com/en/pull-requests/reference/pull-request-merges); [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/); MO-CDT; PDS-CDT; GQS-CDT. Consultar o README central para as versões vigentes da proposta.

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.1 | 17/12/2026 | Padrões consolidados de desenvolvimento |
| 1.2 | 18/12/2026 | Visibilidade privada por padrão, controles de merge e implantação |
