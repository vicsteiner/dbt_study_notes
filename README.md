# dbt_study_notes

A repo for my own dbt study notes

- https://hub.getdbt.com/
- https://docs.getdbt.com/docs/introduction
- https://docs.getdbt.com/docs/build/packages

dbt: data build tool

- used for coding data transformation
- provides modularity and templating feature (jinja temnplating)
- compute is external (Snowlake, Databricks etc.)
- a model is a SELECT clause plus Jinja templating feature

dbt core: CLI tool & open source Python library; you manage it
dbt cloud: managed paid service/product by dbt company; similar to databricks as a product created on top o Spark 
dbt canvas: drag and drop product for dbt non-coding users

Practice

uv docs can be fint at https://docs.astral.sh/uv/

```bash
# initiate project
uv init
# create a .venv folder with your virtual environment
uv sync
# you can activate your environment
source .venv/bin/activate
# add python libraries to the project
uv add dbt-core dbt-databricks
# dbt init for setting up the project and connection
dbt init
```
