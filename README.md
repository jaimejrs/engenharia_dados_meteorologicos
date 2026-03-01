# 🌤️ Pipeline ETL - Clima de Fortaleza

![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)

Este repositório contém um pipeline completo de Extração, Transformação e Carga (ETL) de dados meteorológicos da cidade de Fortaleza (CE). O projeto foi construído para capturar dados climáticos em tempo real, tratá-los e armazená-los em um Data Warehouse, criando uma base histórica pronta para análises e dashboards de Business Intelligence.

> 💡 **Nota:** Este material foi desenvolvido como parte de um projeto prático (*hands-on*) promovido pela **@VBLUUIZA**.

---

## 🛠️ Stacks

<p align="left">
  <strong>Orquestração, Infraestrutura & Versionamento:</strong><br>
  <a href="https://airflow.apache.org/" target="_blank">
    <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=Apache%20Airflow&logoColor=white" alt="Apache Airflow">
  </a>
  <a href="https://www.docker.com/" target="_blank">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  </a>
  <a href="https://ubuntu.com/" target="_blank">
    <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu">
  </a>
    <a href="https://git-scm.com/" target="_blank">
    <img src="https://img.shields.io/badge/GIT-E44C30?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  </a>
</p>

<p align="left">
  <strong>ETL, Análise & Visualização:</strong><br>
  <a href="https://www.python.org/" target="_blank">
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  </a>
  <a href="https://pandas.pydata.org/" target="_blank">
    <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  </a>
  <a href="https://numpy.org/" target="_blank">
    <img src="https://img.shields.io/badge/numpy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  </a>
    <a href="https://matplotlib.org/" target="_blank">
    <img src="https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black" alt="Matplotlib">
  </a>
  <a href="https://seaborn.pydata.org/" target="_blank">
    <img src="https://img.shields.io/badge/Seaborn-9cf?style=for-the-badge&logo=python&logoColor=white" alt="Seaborn">
  </a>
   <a href="https://jupyter.org/" target="_blank">
    <img src="https://img.shields.io/badge/Jupyter-F37626.svg?style=for-the-badge&logo=Jupyter&logoColor=white" alt="Jupyter">
  </a>
</p>

<p align="left">

<p align="left">
  <strong>Banco de Dados:</strong><br>
  <a href="https://www.postgresql.org/" target="_blank">
    <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  </a>


</p>

---

## 🏗️ Arquitetura do Projeto

![Fluxo da Arquitetura de Dados](arquitetura_de_dados_draw.png)

O pipeline funciona de forma automatizada (agendado de hora em hora) seguindo os passos descritos no fluxo acima:

1. **Extract (`extract_data.py`):** Consome a API do OpenWeatherMap para buscar os dados atuais de temperatura, umidade, pressão, etc., salvando o resultado bruto em um arquivo `.json` na camada de `data/`.
2. **Transform (`transform_data.py`):** Lê o `.json`, normaliza as estruturas aninhadas, filtra colunas desnecessárias, renomeia chaves, converte os campos de timestamp (UNIX) para o fuso horário correto e salva os dados limpos em formato colunar `.parquet` para alta performance.
3. **Load (`load_data.py`):** Carrega o arquivo `.parquet` transformado e faz o *append* no banco de dados PostgreSQL utilizando SQLAlchemy.

---

## 🚧 Desafios Resolvidos

Durante o desenvolvimento deste pipeline, lidamos com desafios reais de arquitetura de dados e infraestrutura:

* **Conflito de Portas de Banco de Dados:** Inicialmente, houve um conflito entre a instância nativa do PostgreSQL rodando no Windows (na porta `5432`) e o banco do contêiner Docker. Para garantir a **portabilidade do projeto**, a arquitetura foi refatorada isolando o Data Warehouse 100% no Docker, expondo-o de forma segura na porta `5433`.
* **Gerenciamento de Dependências no Airflow:** Como o Airflow roda em contêineres limpos, lidar com erros de `ModuleNotFoundError` exigiu a injeção automatizada de dependências pesadas (`pandas`, `pyarrow`, `psycopg2`, `sqlalchemy`) via `_PIP_ADDITIONAL_REQUIREMENTS` no momento de subida (build) da imagem.
* **Isolamento de Volumes no Docker:** Para implementar o padrão de *File-Based Handoff* (passagem de arquivos entre tarefas), foi necessário configurar *bind mounts* customizados no `docker-compose.yaml`, permitindo que os *workers* do Airflow escrevessem e lessem nas pastas `/src` e `/data` de forma consistente.
* **Pathing de Módulos Python:** Manipulação do `sys.path` dinamicamente dentro da DAG para que o motor de orquestração localizasse os módulos modulares de ETL extraídos em arquivos separados (`extract_data.py`, etc.).

---

## 🚀 Próximos Passos

* Incremento de informações, criação de painéis / relatórios para a visualização da análise

---

## 📽️ Esse projeto foi possível graças a educadores que estão democratizando o conhecimento da área tech

* Para construção do projeto acesse: [@VBLUUIZA](https://www.youtube.com/watch?v=I8qPqbXQBDU)
* Acompanhe outros educadores: [@teomewhy](https://www.youtube.com/@teomewhy); [@DataEngineerHelp](https://www.youtube.com/@DataEngineerHelp); [@dadoscomrapadura](https://www.youtube.com/@dadoscomrapadura)
