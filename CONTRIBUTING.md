# Contribuindo

Obrigado por contribuir com este repositório.

## Objetivo

Este projeto organiza uma base pública em SQL da tabela de frete ANTT. O foco é manter os dados consistentes, rastreáveis e compatíveis com MySQL 8.

## Diretrizes

- Não altere nomes, descrições, portarias, processos ou valores sem fonte documental verificável.
- Preserve a compatibilidade com MySQL 8.
- Mantenha a estrutura simples e executável diretamente por `schema.sql`, `seeds.sql`, `views.sql` e `full_dump.sql`.
- Não remova histórico de homologações anteriores.
- Ao publicar uma nova homologação, registre a mudança também em `CHANGELOG.md`.

## Como adicionar uma nova homologação

1. Inserir o novo registro em `ANTT_HOMOLOGACAO`.
2. Marcar a homologação anterior como inativa, quando aplicável.
3. Inserir os novos valores em `ANTT_VALOR_TABELA`.
4. Atualizar `docs/origem_dados.md` se a publicação alterar a referência principal do repositório.
5. Registrar a atualização em `CHANGELOG.md`.

## O que evitar

- Ajustes manuais sem referência oficial.
- Alterações em massa sem explicação no changelog.
- Mudanças de estrutura que quebrem as consultas de exemplo.

## Créditos

Projeto mantido por [Gustavo Rodrigues](https://github.com/g10rodrigues).
