# Stock Management

Sistema simples de gestão de stock e vendas para pequenos negócios, feito com **Flask** e **SQLite**.

## Funcionalidades

- **Produtos:** adicionar, editar e eliminar produtos, com quantidade, preço de compra e preço de venda.
- **Entradas de stock:** registo de compras e reposições.
- **Vendas:** registo de vendas com verificação do stock disponível (não permite vender mais do que existe).
- **Movimentos:** histórico de entradas e saídas.
- **Fluxo de caixa:** registo de movimentos de caixa (descrição, valor e data).
- **Relatórios** com exportação em PDF: vendas, geral, entradas, produtos com stock baixo e fluxo de caixa.

## Tecnologias

Python 3, Flask, SQLite e ReportLab (geração de PDF).

## Como executar

```bash
git clone https://github.com/LidsonPave/stock-management.git
cd stock-management
pip install flask reportlab
python app.py
```

Abra `http://127.0.0.1:5000` no navegador.

## Notas

- O repositório inclui uma base de dados de exemplo (`database/database.db`), com as tabelas necessárias e dados fictícios. O ficheiro `database/init_db.py` é o script inicial e cria apenas a tabela de produtos.
- Projecto de aprendizagem. Antes de o usar num ambiente real, altere a `secret_key` em `app.py` e acrescente autenticação.

## Autor

Lidson Pave — [@LidsonPave](https://github.com/LidsonPave)
