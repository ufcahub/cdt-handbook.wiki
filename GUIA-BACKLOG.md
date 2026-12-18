# Guia de Backlog — GitHub Projects

Este guia é orientativo, não exige templates ou estimativas formais. As unidades de trabalho são tarefas e bugs. Adapte o nível de detalhe à necessidade.

## Quadro

Backlog → To Do → In Progress → Review & Testing → Done.

Sinalize bloqueios e mantenha responsável e motivo visíveis. Limite sugerido: um item ativo por integrante, ou um item compartilhado quando a equipe trabalha em conjunto.

## Exemplo de tarefa

**Título:** Implementar busca de equipamentos  
**Objetivo:** Permitir localizar equipamentos pelo nome.  
**Critérios de aceite:** A busca retorna resultados pertinentes e apresenta estado vazio quando não encontra correspondências.  
**Responsável:** [Nome]  
**Evidência/PR:** [Link]

## Exemplo de bug

**Título:** Corrigir resultado vazio exibido indevidamente  
**Classificação:** [Crítico / não crítico]  
**Comportamento esperado e atual:** [ ]  
**Como reproduzir:** [Passos ou evidência segura]  
**Responsável:** [Nome]  
**Evidência/PR:** [Link]

## Antes de começar
Objetivo e critério claros, prioridade e dependências compreendidas. Incertezas significativas tornam-se tarefas de investigação.

## Antes de concluir
Critérios atendidos, revisão e validação por colega, CI aplicável aprovada (build, lint, unitários e cobertura de 80%), documentação necessária e evidência vinculada. Se houver aceite institucional indispensável, aguardar sua confirmação.

## Pull Request (exemplo opcional)

Título: feat: adicionar busca de equipamentos

- Resumo: [O que mudou e por quê.]
- Issue: [Link.]
- Evidências: [Testes e validação, quando aplicáveis.]

Uma aprovação de outro integrante e Squash Merge; não há template obrigatório.
