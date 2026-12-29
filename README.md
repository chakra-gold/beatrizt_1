# Olinda

Página em React que consulta a cotação do dólar (PTAX) por período na API pública
[Olinda](https://olinda.bcb.gov.br/) do Banco Central do Brasil. A pessoa escolhe a data de início e a de fim, e a
tabela mostra a cotação de compra, a de venda e a data e hora de cada cotação.

## Recap (2023)

- **28/07/2023:** projeto criado com o Create React App e, no mesmo dia, a primeira versão da consulta (campos de
  data, chamada ao serviço `CotacaoDolarPeriodo` da Olinda e tabela com Bootstrap).
- **Estado:** sem commits desde 28/07/2023.

Histórico em [CHANGELOG.md](CHANGELOG.md).

## Stack

- React 18 com Create React App (`react-scripts` 5)
- Bootstrap 5 para o layout da tabela e do formulário
- `fetch` direto do navegador para a API Olinda (sem backend, sem chave)

## Como rodar

```bash
npm install
npm start       # desenvolvimento em http://localhost:3000
npm run build   # build de produção em build/
npm test        # testes do react-scripts
```
