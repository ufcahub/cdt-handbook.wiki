# Kit de modelos de artefatos — CDT / UFCA Hub

Versão 1.1 | 18/12/2026 | Proposta sujeita à validação da coordenação.

Este kit fornece modelos reutilizáveis para as microequipes da Célula de Desenvolvimento Tecnológico. Alinhado ao MO-CDT, MGI-CDT, PDS-CDT, GPD-CDT, GQS-CDT. Consultar o README central da metodologia para versões.

## Como utilizar

1. Copie somente os modelos necessários para o repositório do projeto e remova o prefixo TEMPLATE do nome.
2. Substitua os campos entre colchetes. Remova as instruções e exemplos que não se aplicarem.
3. Registre decisões e pendências reais; use “a confirmar” quando faltar validação.
4. Mantenha os arquivos atualizados e vincule evidências às issues. Não duplique informações já registradas no GitHub Projects.
5. Não inclua credenciais, tokens, dados pessoais desnecessários ou informações institucionais restritas.

## Quando utilizar

| Artefato | Momento | Uso |
|---|---|---|
| DIP | Iniciação | Essencial |
| Discovery | Investigação e concepção | Essencial; cresce conforme descobertas |
| Guia de backlog | Durante todo o projeto | Essencial: manter backlog; guia de preenchimento é opcional |
| Arquitetura | Planejamento técnico e evolução | Registrar decisões proporcionais à complexidade |
| README | Criação dos repositórios | Essencial para código |
| Registro de ciclo | A cada 14 dias | Essencial; pode ser registrado no quadro equivalente |
| Implantação e continuidade | Antes de produção e transferência | Essencial quando aplicável |
| Protótipo e ADR | Conforme necessidade | Opcionais |
| Guia de portfólio | Recebimento e acompanhamento de demandas | Referência para GitHub Projects; não exige formulário do solicitante |
| Inicialização de projeto | Antes de iniciar a execução | Checklist reutilizável ou automação equivalente |
| Registro de integrantes e equipes | Entrada e mudança de disponibilidade/alocação | Interno e restrito; pode ser substituído pelo CDT Bot |
| Onboarding e offboarding | Entrada, transferência e saída | Checklist ou automação equivalente |

O registro de ciclo também serve ao relatório quinzenal; não criar um relatório duplicado. A política de backup é definida por projeto no checklist de implantação e continuidade.

Nenhum modelo de issue ou Pull Request precisa ser instalado como template obrigatório. O guia de backlog oferece exemplos livres. Nos projetos sem interface, código ou produção, justificar os itens não aplicáveis.

## Sugestão de organização

```text
[projeto]-docs/
  DIP.md
  DISCOVERY.md
  ARQUITETURA.md
  IMPLANTACAO-CONTINUIDADE.md
  ciclos/
    CICLO-01.md
    CICLO-02.md
[projeto]-frontend/
  README.md
[projeto]-backend/
  README.md
GitHub Projects: quadro e issues
```

É possível juntar documentos pequenos quando isso facilitar a manutenção. Para projetos com duas aplicações, manter README e instruções de execução em cada repositório.
