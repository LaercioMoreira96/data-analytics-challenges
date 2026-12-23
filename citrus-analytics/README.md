# 🍊 Citrus Analytics

Projeto de ponta a ponta feito **em prazo curto**, para mostrar a uma empresa como eu trabalharia atendendo clientes com pouco tempo de entrega.

![Painel de produção citrícola](dashboard/screenshot.png)

```mermaid
flowchart LR
    A[API do IBGE] --> B[Extração e validação<br>Python, Pydantic]
    C[Base de produção] --> D[Tratamento e modelagem<br>SQL, SQLite]
    B --> D
    D --> E[Modelo estrela<br>CSV] --> F[Painel<br>Power BI]
```

- [Extração](extraction/request_api_ibge.py): municípios e regiões, com nova tentativa quando a API falha
- [Tratamento](sql/etl.py): limpeza, cruzamento com os municípios e produtividade por hectare
- [Decisões técnicas](docs/README.md): o que deu errado nos dados e como resolvi

`Python` `Pandas` `Pydantic` `SQL` `Power BI`
