# Olá, eu sou David Enéas 👋

**Data Engineering · Data Science · Backend**

Graduando em Ciência da Computação na UFAL. Gosto de construir sistemas que tornam dados mais confiáveis, acessíveis e úteis — da integração de APIs à análise e ao aprendizado de máquina.

[LinkedIn](https://www.linkedin.com/in/eneasdavid/) · [Portfólio](https://github.com/EneasDavid/portfolio)

```sql
CREATE TABLE profile (
    username  TEXT PRIMARY KEY,
    name      TEXT NOT NULL,
    location  TEXT,
    role      TEXT,
    focus     TEXT[],
    stack     TEXT[],
    learning  BOOLEAN NOT NULL DEFAULT TRUE
);

INSERT INTO profile (username, name, location, role, focus, stack)
VALUES (
    'EneasDavid',
    'David Enéas Ferreira',
    'Maceió, Brasil',
    'Pesquisador e desenvolvedor backend',
    ARRAY['Data Engineering', 'Data Science'],
    ARRAY['Python', 'SQL', 'PostgreSQL', 'Go', 'Docker']
);

-- Curiosidade: nunca fica NULL.
SELECT name, focus, stack FROM profile WHERE learning = TRUE;
```

## O que estou construindo e estudando

- **Engenharia de Dados:** qualidade, profiling, modelagem, SQL e pipelines. Experimentos com [Whylogs](https://github.com/EneasDavid/DQ_whylog), [Soda Core](https://github.com/EneasDavid/Soda-core), [dbt Core](https://github.com/EneasDavid/dbt-core) e [Evidently](https://github.com/EneasDavid/evidently).
- **Ciência de Dados:** análise exploratória, estatística e modelos. [Ciência de Dados](https://github.com/EneasDavid/Ciencia_de_dados), [Machine Learning](https://github.com/EneasDavid/aprendizadoMaquina) e [Deep Learning](https://github.com/EneasDavid/dl-2024-2).
- **Backend:** APIs, integração de sistemas e automação. [Dbback](https://github.com/EneasDavid/Dbback) e [Memória Urbana Maceió](https://github.com/EneasDavid/memoria-urbana-maceio).

## 🏆 Cursos e certificações

| Dados | Cloud e bancos de dados | Software e segurança |
| :--- | :--- | :--- |
| ![DataCamp](https://img.shields.io/badge/DataCamp-SQL%20Avan%C3%A7ado-03EF62?style=for-the-badge&logo=datacamp&logoColor=white) | ![Oracle Cloud](https://img.shields.io/badge/Oracle-Cloud%20Infrastructure-C74634?style=for-the-badge&logo=oracle&logoColor=white) | ![OxeTech](https://img.shields.io/badge/OxeTech-Back--End%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) |
| ![DataCamp](https://img.shields.io/badge/DataCamp-Python%20Avan%C3%A7ado-03EF62?style=for-the-badge&logo=datacamp&logoColor=white) | ![Oracle MySQL](https://img.shields.io/badge/Oracle-Trilhas%20MySQL-00618A?style=for-the-badge&logo=mysql&logoColor=white) `1Z0-922` · `1Z0-908` · `1Z0-909` | ![NEES](https://img.shields.io/badge/NEES-Prote%C3%A7%C3%A3o%20de%20Dados-315B7D?style=for-the-badge) Proteção de Dados e Segurança da Informação |

## Ferramentas

![Python](https://img.shields.io/badge/Python-164E63?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-0E7490?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

*Porque uma boa decisão começa com dados em que podemos confiar.*
