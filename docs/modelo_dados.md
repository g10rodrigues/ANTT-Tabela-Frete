# Modelo de Dados

## Visão geral

O banco foi organizado em tabelas de domínio, uma tabela de homologação e uma tabela de valores.

- `TIPO_CARGA` guarda os tipos de carga.
- `COEFICIENTE_CUSTO` guarda os coeficientes de custo CCD e CC.
- `TIPO_TABELA` guarda as tabelas A, B, C e D.
- `HOMOLOGACAO` guarda a versão publicada da tabela, com portaria, datas, processo e dados de referência do diesel.
- `VALOR_TABELA` guarda os valores por homologação, tipo de carga, coeficiente, tipo de tabela e quantidade de eixo.

## Relacionamentos

- `VALOR_TABELA.ID_HOMOLOGACAO` referencia `HOMOLOGACAO`.
- `VALOR_TABELA.ID_TIPO_CARGA` referencia `TIPO_CARGA`.
- `VALOR_TABELA.ID_COEFICIENTE_CUSTO` referencia `COEFICIENTE_CUSTO`.
- `VALOR_TABELA.ID_TIPO_TABELA` referencia `TIPO_TABELA`.

## Objetivo da modelagem

Esse modelo permite versionar a tabela de frete por homologação e consultar os valores de forma consistente, tanto diretamente nas tabelas quanto pela view consolidada.
