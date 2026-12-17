<div align="center">

# ⚙️ API Integrada de Empresas

**API REST com FastAPI para gerir empresas, faturamento, produtos e avaliações de diretores, com endpoints de insights de negócio.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

## 📌 Sobre

Back-end que centraliza os dados de várias empresas (cadastro, faturamento, produtos vendidos e avaliações de diretores) e já entrega análises prontas, como faturamento mensal, produtos de maior lucro e ranking de diretores. O dashboard que consome esta API está em [streamlit_integration](https://github.com/Juauvitorsm/streamlit_integration).

## ✨ Destaques

- **Autenticação completa**: cadastro, login com **access token e refresh token** (JWT) e rota `/users/me`
- **CRUD** de empresas, faturamento, produtos vendidos, detalhes de produtos e avaliações
- **Endpoints analíticos** com agregações em SQL
- Código organizado em módulos (`auth` e `api`) com models, schemas Pydantic e routers
- **Pronto para deploy** (Procfile)

## 🔌 Endpoints principais

| Grupo | Rotas |
|---|---|
| Auth | `POST /auth/register` · `POST /auth/token` · `POST /auth/token/refresh` · `GET /auth/users/me` |
| Empresas | `GET/POST /api/empresas/` · `PUT /api/empresas/{id}` |
| Faturamento | `GET/POST /api/faturamento/` · `PUT /api/faturamento/{id}` |
| Produtos | `/api/produtos/` · `/api/produtos_vendidos/` · `/api/detalhes_produtos/` |
| Avaliações | `GET/POST /api/avaliacoes/` · `PUT /api/avaliacoes/{id}` |
| Insights | `/api/insights/` · `/api/insights/maior_lucro/` · `/api/faturamento_mensal_por_empresa/` · `/api/faturamento_por_produto` |
| Diretores | `/api/melhoresdiretores/` · `/api/pioresdiretores/` · `/api/media_notas_diretor/` |

As rotas `/api` são protegidas por token JWT. Documentação interativa em `/docs`.

## 🏗️ Arquitetura

```mermaid
flowchart LR
    C[Cliente / Streamlit] -->|Bearer JWT| R1[Router /auth]
    C -->|Bearer JWT| R2[Router /api]
    R1 --> DB[(PostgreSQL)]
    R2 --> DB
```

## 🚀 Como rodar

```bash
git clone https://github.com/Juauvitorsm/api-integrada-fastapi.git
cd api-integrada-fastapi
pip install -r requirements.txt

# defina a conexão com o banco
export DATABASE_URL=postgresql://usuario:senha@localhost:5432/banco

uvicorn main:app --reload
```

## 🧰 Stack

Python · FastAPI · SQLAlchemy · PostgreSQL · Pydantic · python-jose · passlib (bcrypt)

---

<div align="center">

Feito por **João Vitor Sousa Martins** · [LinkedIn](https://www.linkedin.com/in/joao-vitor-sousa-martins/) · [GitHub](https://github.com/Juauvitorsm)

</div>
