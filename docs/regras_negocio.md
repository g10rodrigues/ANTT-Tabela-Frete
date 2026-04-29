# Regras de Negócio

## Tabelas ANTT

- A `Tabela A` representa o transporte rodoviário de carga lotação com contratação da composição veicular ou caminhão simples.
- A `Tabela B` representa o transporte rodoviário de carga lotação com contratação apenas da unidade de tração.
- A `Tabela C` representa operações de alto desempenho com contratação da composição veicular ou caminhão simples.
- A `Tabela D` representa operações de alto desempenho com contratação apenas da unidade de tração.

## Coeficientes

- `CCD` é o coeficiente de deslocamento expresso em `R$/km`.
- `CC` é o coeficiente de carga e descarga expresso em `R$`.

## Homologação

- Cada homologação representa uma versão oficial publicada da tabela.
- A homologação funciona como mecanismo de versionamento de preço.
- A homologação vigente pode ser identificada pelo campo `ATIVO`.

## Formação do valor

- O valor final do frete depende da distância percorrida.
- O valor final também depende do tipo de carga.
- O valor final depende da quantidade de eixos.
- O valor final depende do tipo de tabela aplicável à operação.
- O valor final depende da homologação vigente no momento da consulta.
