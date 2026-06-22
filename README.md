# 📊 Projeto BI - Recursos Humanos

Projeto desenvolvido em Power BI com o objetivo de transformar dados de Recursos Humanos em informações úteis para apoiar a tomada de decisões.

A análise foi construída utilizando a base IBM HR Analytics Employee Attrition & Performance, abordando aspectos relacionados ao perfil dos colaboradores, remuneração, turnover e satisfação dos funcionários.

---

# 🛠 Ferramentas Utilizadas

- Power BI
- Power Query
- DAX
- Excel

---

# 📂 Base de Dados

Base utilizada:

IBM HR Analytics Employee Attrition & Performance Dataset

https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

O arquivo utilizado no projeto está disponível na pasta:

```text
archive/WA_Fn-UseC_-HR-Employee-Attrition.csv
```

---

# 🧹 Tratamento dos Dados

Durante a preparação dos dados foram realizadas as seguintes etapas:

- Verificação e ajuste dos tipos de dados;
- Limpeza e padronização das informações;
- Remoção de colunas desnecessárias;
- Criação de medidas em DAX;
- Construção dos indicadores utilizados nos dashboards.

### Dados brutos

![Dados Brutos](Imagens/Bruto.png)

### Dados tratados e medidas DAX

![Dados Tratados](Imagens/Dados%20Tratados%20e%20Dax.png)

---

# 📈 Dashboard 1 - Visão Geral da Força de Trabalho

Página destinada à análise do perfil dos colaboradores da empresa.

### Principais indicadores

- Quantidade de funcionários;
- Idade média;
- Salário médio;
- Tempo médio na empresa.

### Principais análises

- Salário médio por departamento;
- Funcionários por cargo;
- Distribuição por gênero;
- Distribuição por faixa etária;
- Distribuição da escolaridade;
- Distribuição por estado civil.

![Dashboard Visão Geral](Imagens/Dashboard%20Visão%20Geral%20de%20Força%20de%20Trabalho.png)

---

# 💰 Dashboard 2 - Salários e Remuneração

Página voltada para análise da remuneração dos colaboradores.

### Principais análises

- Salário médio por departamento;
- Salário médio por cargo;
- Salário médio por área de formação;
- Distribuição salarial;
- Cargos mais bem remunerados.

![Dashboard Salários e Remuneração](Imagens/Dashboard%20Salários%20e%20Remuneração.png)

---

# 🔄 Dashboard 3 - Turnover e Satisfação

Página focada na análise da rotatividade dos funcionários e fatores relacionados aos desligamentos.

### Principais indicadores

- Funcionários desligados;
- Taxa de turnover;
- Satisfação média;
- Work-Life Balance médio.

### Principais análises

- Turnover por departamento;
- Turnover por cargo;
- Satisfação por departamento;
- Work-Life Balance por departamento;
- Horas extras x desligamento;
- Relação entre satisfação e turnover.

![Dashboard Turnover e Satisfação](Imagens/Dashboard%20Turnover%20e%20Satisfação.png)

---

# 📁 Arquivos do Projeto

```text
Projeto-bi-rh
│
├── Imagens
│
├── archive
│   ├── Dashboard RH.pbix
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
│
└── README.md
```

---

# 🎯 Principais Insights

- Alguns departamentos apresentam níveis de turnover mais elevados.
- A distribuição salarial varia entre áreas e cargos.
- Funcionários que realizam horas extras tendem a apresentar maior índice de desligamento.
- A análise permite identificar características importantes do perfil da força de trabalho.

---

# 👨‍💻 Autor

Desenvolvido por **Willian Cardoso** - Vamos nos conectar!
<p align="center">
  <a href="https://www.linkedin.com/in/willian-cardoso-33a5171b0/">
    <img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>

  <a href="mailto:wiliancardosom21@gmail.com">
    <img src="https://img.shields.io/badge/-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
</p>
