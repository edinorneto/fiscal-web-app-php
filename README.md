# Cadastro fiscal e consulta tributária (PHP)

Aplicação web para cadastrar produtos e consultar os dados tributários que vão na nota fiscal: CFOP, CST, código de tributação do ICMS e alíquotas de ICMS, IPI, PIS e COFINS. O resultado depende do regime tributário escolhido e do estado de destino.

A ideia veio do meu trabalho na área fiscal. Toda vez que alguém vai emitir uma NF-e precisa saber qual regra vale para aquele produto naquela operação, e normalmente isso fica numa planilha ou na cabeça de alguém.

**As regras e alíquotas deste projeto são fictícias.** Não use para apuração real.

![Menu](screenshots/menu.png)
![Consulta](screenshots/consultation.PNG)
![Resultado](screenshots/output.PNG)
![Produtos](screenshots/stash.PNG)

## Como rodar

Precisa de PHP 8.

```bash
git clone https://github.com/edinorneto/fiscal-web-app-php.git
cd fiscal-web-app-php
php -S localhost:8000
```

Depois é só abrir http://localhost:8000. O arquivo `cadastro_produtos.json` é criado no primeiro cadastro.

## O que dá para fazer

- Cadastrar produto com nome, descrição, preço, categoria, estoque, unidade e NCM (8 dígitos).
- Listar, editar, ativar/desativar e apagar produtos.
- Consultar a tributação de um produto ativo escolhendo o regime e o destino.

Regimes simulados:

- Convênio XX: isenção nas vendas dentro de SC e redução de base nas interestaduais.
- TTD XX: diferimento em todos os destinos.

Destinos: SC (operação interna) e PR, RS, MT e MS (interestaduais).

## Exemplo

Produto Ureia Agrícola, NCM 31021010, consultado com Convênio XX e destino PR. O sistema devolve:

```
CFOP:       6102 – Venda interestadual nacional
CST:        7 – Importada sem similar nacional
Cód. Trib.: 020
ICMS: 6,0%  |  IPI: 0%  |  PIS: 0%  |  COFINS: 0%
```

## Como o código está organizado

Cada tela tem seu arquivo (`cadastro.php`, `consulta.php`, `produtos.php`, `editar.php`) e cada ação que recebe POST tem o seu `process_*.php`, que valida os dados, chama a camada de dados e redireciona. Não usa framework.

- `data.php` é o único arquivo que lê e grava o JSON.
- `tax_rules.php` guarda as regras num array indexado por regime e destino. Para incluir uma regra nova basta adicionar uma entrada, sem mexer na consulta.
- `config.php` tem o caminho do arquivo de dados e o fuso horário.

Como os dados ficam num arquivo, a gravação tem alguns cuidados: `flock` para leitura e escrita não se atropelarem, escrita num arquivo temporário seguida de `rename` (assim o JSON nunca fica pela metade) e um backup com data e hora antes de cada gravação.

## Limitações

- JSON em vez de banco de dados. Serve para estudo, mas não escala, e os backups se acumulam na pasta.
- A tabela de regras repete muita coisa entre os estados. Num banco isso seria normalizado.
- Não tem testes automatizados nem login.

## Origem

Este projeto é a versão web do [cadastro-consulta](https://github.com/edinorneto/cadastro-consulta), que fiz antes em Python, rodando no terminal.
