# ANTT-Tabela-Frete

Base SQL pública para consulta da tabela de frete da ANTT, com estrutura relacional, registros iniciais, homologações, valores de referência e uma view consolidada para facilitar consultas.

## Estrutura

```text
ANTT-Tabela-Frete/
├── CHANGELOG.md
├── CITATION.cff
├── CONTRIBUTING.md
├── README.md
├── LICENSE
├── database/
│   ├── schema.sql
│   ├── seeds.sql
│   ├── views.sql
│   └── full_dump.sql
├── docs/
│   ├── modelo_dados.md
│   ├── regras_negocio.md
│   └── origem_dados.md
└── examples/
    ├── consultas.sql
    └── calculo_frete.sql
```

## Como usar

Requisitos:

- MySQL 8
- Banco criado com `utf8mb4`

Crie um banco vazio e execute:

```sql
CREATE DATABASE antt_tabela_frete
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE antt_tabela_frete;
SOURCE database/schema.sql;
SOURCE database/seeds.sql;
SOURCE database/views.sql;
```

## Alternativa com dump completo

Para carregar tudo em uma única etapa:

```sql
CREATE DATABASE antt_tabela_frete
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE antt_tabela_frete;
SOURCE database/full_dump.sql;
```

## Exemplo de consulta

```sql
SELECT
    NUMERO_PORTARIA,
    TIPO_TABELA,
    TIPO_CARGA,
    COEFICIENTE_CUSTO,
    UNIDADE,
    QTD_EIXO,
    VALOR
FROM VW_CONSOLIDADO
WHERE ATIVO = 1
ORDER BY
    ID_TIPO_TABELA,
    ID_TIPO_CARGA,
    ID_COEFICIENTE_CUSTO,
    QTD_EIXO;
```

## Fonte dos dados

- Portaria SUROC nº 4, de 20 de março de 2026
- Ministério dos Transportes
- Agência Nacional de Transportes Terrestres - ANTT
- Processo nº 50500.018722/2026-03
- Preço Diesel S10: R$ 7,35 por litro
- Semana de referência: 15/03/2026 a 21/03/2026

## Manutenção

Mantido por [Gustavo Rodrigues](https://github.com/g10rodrigues).

## Contribuição e histórico

- Regras para contribuição: ver `CONTRIBUTING.md`
- Histórico de alterações: ver `CHANGELOG.md`
- Metadados de citação: ver `CITATION.cff`

## Observação

Este projeto é uma organização pública de dados e não é um repositório oficial da ANTT.
