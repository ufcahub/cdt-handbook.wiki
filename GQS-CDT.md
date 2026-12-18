# Guia de Qualidade de Software da CDT (GQS-CDT)

**UFCA Hub — Célula de Desenvolvimento Tecnológico** | Versão 1.1 | 18/12/2026  
**Situação:** versão consolidada com as decisões da equipe; pendente de validação da coordenação.

## 1. Objetivo

Garantir um padrão mínimo de qualidade para os produtos da CDT, compatível com microequipes de dois ou três integrantes, incluindo estudantes iniciantes. Complementa o PDS-CDT e o GPD-CDT. A qualidade é responsabilidade compartilhada e deve ser incorporada ao desenvolvimento, não apenas à homologação.

## 2. Código simples e legível

O padrão adota Clean Code básico, simplicidade (KISS) e prevenção de duplicação desnecessária (DRY), traduzidos em regras práticas:

1. Utilizar nomes descritivos em inglês para variáveis, funções e classes.
2. Manter funções e componentes com responsabilidade clara e tamanho compreensível.
3. Evitar duplicar regras de negócio; reutilizar código quando houver benefício real.
4. Preferir a solução mais simples que atenda ao requisito, sem antecipar funcionalidades.
5. Separar responsabilidades de interface, lógica de negócio e acesso a dados quando aplicável.
6. Remover código morto e comentários desatualizados; explicar decisões não óbvias.
7. Usar ESLint e Prettier em projetos JavaScript/TypeScript, com equivalentes para outras linguagens.

SOLID e outras práticas arquiteturais são referências de aprendizado e podem ser aplicadas quando úteis, sem exigir formalmente todos os princípios em cada alteração. Clean Architecture, padrões de projeto específicos e camadas adicionais não são obrigatórios.

## 3. Testes e cobertura

| Tipo | Padrão |
|---|---|
| Testes unitários | Obrigatórios para toda funcionalidade implementada ou modificada, sobre o comportamento testável |
| Testes de integração | Opcionais; recomendados quando integrações e riscos justificarem |
| Testes E2E automatizados | Opcionais |
| Validação manual | Obrigatória nos fluxos principais pertinentes à entrega, com evidência registrada |
| Cobertura mínima | 80% do código testável, separadamente em front-end e back-end |

Como métrica inicial de fácil adoção, utilizar cobertura de linhas (mínimo global de 80% em cada aplicação/repositório de código). A métrica não substitui bons testes; cobrir casos positivos, erros, limites e regras relevantes. Cobertura de branches pode ser acompanhada sem meta obrigatória geral.

Excluir somente código comprovadamente não testável ou fora do escopo de testes unitários (por exemplo, arquivos gerados automaticamente e configurações declarativas), com justificativa registrada no repositório e revisão da liderança técnica. Não excluir código funcional para alcançar a meta. Repositórios exclusivamente documentais não se submetem à cobertura.

## 4. Integração contínua e revisão

A CI deve executar build, lint, testes unitários e verificar a cobertura mínima de 80%, quando aplicáveis. Configurar esses checks como requisitos de merge na main quando o plano permitir. Quando não houver imposição automática, verificar manualmente o resultado da CI e a aprovação de outro integrante antes do merge e registrar a limitação. Não integrar se qualquer requisito falhar ou estiver pendente.

Todos os Pull Requests seguem o GPD-CDT: uma aprovação de outro integrante, Squash Merge e rastreabilidade. O revisor verifica:

- funcionamento e critérios de aceite;
- legibilidade, simplicidade e facilidade de manutenção;
- segurança básica e tratamento de erros;
- testes, cobertura e ausência de regressões relevantes;
- documentação alterada, quando necessário.

Outro integrante valida funcionalmente a entrega. Isso não substitui o aceite institucional quando necessário. Pair Programming é recomendado para tarefas complexas, aprendizagem ou diagnóstico de problemas; não é obrigatório em todas as atividades.

## 5. Segurança, privacidade e acessibilidade

Usar OWASP Top 10 como referência de conscientização sobre riscos em aplicações web. Aplicar conforme o contexto: validação de entradas no servidor, autenticação e autorização quando necessárias, proteção de segredos e dados pessoais, dependências confiáveis e tratamento seguro de erros. Não usar dados reais de forma indevida em testes ou ferramentas de IA.

Adotar WCAG como referência desde a concepção: navegação por teclado, foco visível, rótulos de campos, contraste, texto alternativo quando pertinente e mensagens compreensíveis. Aplicações web para usuários finais devem ser responsivas e testadas em tamanhos de tela adequados. Isso não constitui declaração de conformidade formal com WCAG.

## 6. Bugs e dívida técnica

| Classificação | Critério | Tratamento |
|---|---|---|
| Crítico | Interrompe fluxo essencial, causa risco relevante a dados/segurança ou impossibilita uso importante | Comunicar a liderança, avaliar contenção e priorizar resolução imediata conforme impacto e disponibilidade; impedir entrega afetada |
| Não crítico | Demais problemas, com impacto limitado ou alternativa de uso | Registrar e priorizar no backlog de acordo com gravidade, impacto e risco |

Se houver incidente de produção, acionar os responsáveis e seguir os procedimentos institucionais aplicáveis. A CDT não assume disponibilidade permanente fora do horário acordado.

Dívida técnica deve ser registrada como tarefa, com problema, impacto e prioridade; não exigir refatoração de todo o sistema em cada PR.

## 7. Definition of Done (DoD)

Para concluir uma atividade de desenvolvimento:

- [ ] Critérios de aceite atendidos e validação funcional realizada por outro integrante.
- [ ] Código legível, revisado e aprovado por outro integrante.
- [ ] Build, lint, testes unitários e cobertura de 80% aprovados na CI, quando aplicáveis.
- [ ] Fluxos principais pertinentes validados manualmente; evidência registrada.
- [ ] Problemas críticos da entrega resolvidos; demais pendências registradas.
- [ ] Aspectos pertinentes de segurança, responsividade e acessibilidade verificados.
- [ ] Documentação necessária atualizada; PR vinculado à atividade e integrado por Squash Merge.

Para atividades de Discovery, design e documentação, adaptar os critérios à natureza do artefato: revisão por colega, critérios de aceite e evidência de validação. Se o aceite externo for indispensável e estiver pendente, não declarar a atividade concluída.

## 8. Implantação e indicadores

O líder técnico autoriza e conduz tecnicamente o deploy de uma versão validada, desde que o produto e o ambiente possuam autorização institucional prévia e as condições de operação estejam acordadas. Conferir CI, validação, ausência de bugs críticos relevantes, configuração, backup e reversão quando aplicáveis. Preferir pipeline GitHub Actions com autorização técnica para publicação; seguir a política de backup definida pelo projeto. Registrar versão e verificar os fluxos principais após a implantação.

Acompanhar indicadores simples por ciclo, preferencialmente a partir do GitHub: cobertura por aplicação, bugs críticos/não críticos, falhas de CI e Pull Requests revisados. Usar os dados para melhorar o processo, não ranquear integrantes. Não estabelecer metas adicionais além dos critérios já acordados.

## Referências

- OWASP Top 10: https://owasp.org/projects/top-ten/
- W3C WAI, WCAG: https://www.w3.org/WAI/standards-guidelines/wcag/
- PDS-CDT, GPD-CDT — documentos internos de referência. Consultar o README central para as versões vigentes da proposta.

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 17/12/2026 | Guia consolidado de qualidade |
| 1.1 | 18/12/2026 | Harmonização de controles de merge, implantação e backups |
