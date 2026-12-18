<div align="center">

<img src="static/logo.png" alt="GhostPave" width="420" />

# 📦 GhostPave

### Sistema de Gestão de Estoque — inteligente e conectado

Controle o seu stock, as vendas e o fluxo de caixa num só lugar, com relatórios profissionais em PDF.

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![ReportLab](https://img.shields.io/badge/ReportLab-PDF-B22222?style=for-the-badge)

</div>

---

## 📖 Sobre

O **GhostPave** é uma aplicação web para pequenos negócios que querem saber, em qualquer momento, **o que têm em stock, o que venderam e quanto dinheiro entrou e saiu**. Os valores são apresentados em **Meticais (MT)**.

## ✨ Funcionalidades

| | Módulo | Descrição |
| --- | --- | --- |
| 📊 | **Dashboard** | Indicadores do negócio logo no início |
| 🛒 | **Produtos** | Cadastro, edição e eliminação, com quantidade, preço de compra, preço de venda e stock mínimo |
| 📥 | **Entradas** | Registo de compras e reposições de stock |
| 💵 | **Vendas** | Registo de vendas, com verificação do stock disponível (não deixa vender mais do que existe) |
| 🔄 | **Movimentos** | Histórico de todas as entradas e saídas |
| 💰 | **Fluxo de caixa** | Registo de levantamentos e saldo do caixa |
| 📄 | **Relatórios** | Exportação em PDF |

### 📊 Indicadores do dashboard

- 📦 **Produtos:** total de produtos cadastrados
- 📚 **Estoque:** total de unidades em stock
- 💵 **Investimento:** valor investido no stock actual
- 💰 **Venda potencial:** valor se todo o stock fosse vendido
- 📈 **Lucro potencial:** diferença entre a venda potencial e o investimento
- ⚠️ **Estoque baixo:** produtos que atingiram o stock mínimo

### 📄 Relatórios em PDF

- 🧾 Relatório de vendas
- 📋 Relatório geral
- 📥 Relatório de entradas
- ⚠️ Relatório de produtos com estoque baixo
- 💰 Relatório de fluxo de caixa

## 🧰 Tecnologias

| Área | Tecnologias |
| --- | --- |
| Back-end | Python 3 e Flask |
| Base de dados | SQLite |
| Interface | HTML, CSS e templates Jinja2 |
| Relatórios | ReportLab |

## ✅ Pré-requisitos

- 🐍 [Python 3](https://www.python.org/downloads/)
- 🔧 [Git](https://git-scm.com)

## 🚀 Clonar e executar

**1. Clonar o repositório**

```bash
git clone https://github.com/LidsonPave/stock-management.git
cd stock-management
```

**2. (Opcional) Criar um ambiente virtual**

```bash
python -m venv venv
source venv/bin/activate        # Linux e macOS
venv\Scripts\activate           # Windows
```

**3. Instalar as dependências**

```bash
pip install flask reportlab
```

**4. Iniciar a aplicação**

```bash
python app.py
```

Abra no navegador: **http://127.0.0.1:5000**

> 📱 **No Android (Termux):** instale primeiro o Python com `pkg install python`, e siga os mesmos passos.

## 🗂️ Estrutura do projecto

```text
stock-management/
├── app.py              # Aplicação Flask: rotas e regras de negócio
├── pdf_generator.py    # Geração dos relatórios em PDF (ReportLab)
├── database/           # Base de dados SQLite de exemplo e script inicial
├── templates/          # Páginas HTML (Jinja2)
├── static/             # Estilos (CSS) e logótipo
└── images/             # Imagens do projecto
```

## 🗄️ Base de dados

A base de dados `database/database.db` já vem incluída, com as tabelas necessárias e **dados fictícios** de exemplo:

| Tabela | Conteúdo |
| --- | --- |
| `products` | Produtos, quantidades, preços e stock mínimo |
| `stock_movements` | Entradas e saídas de stock |
| `cash_flow` | Movimentos do caixa |
| `users` | Utilizadores (reservada para o login) |

## ⚠️ Notas

- 🎓 Projecto de aprendizagem, em evolução.
- 🔐 A página de login ainda não está ligada à aplicação. Antes de o usar num ambiente real, acrescente autenticação e altere a `secret_key` em `app.py`.
- 🛠️ O servidor corre em modo de desenvolvimento (`debug=True`), que não deve ser usado em produção.

## 👨‍💻 Autor

**Lidson Pave**

[![GitHub](https://img.shields.io/badge/GitHub-LidsonPave-181717?style=flat&logo=github)](https://github.com/LidsonPave)
