## Datalake and Lakehouse Family
- Apache Iceberg, deeplake for analytics
- Paimon for fast ingest
- Execution engines: Spark, Trino
- Enterprise: Snowflake, databricks 

## Key Properties
- Limited concurrent update rate
- Lower performance, higher cost/query
- Behind on emerging patterns, vector, unstructured data

### Apache Iceberg
Definition: open standard for tables with SQL behavior
One of the biggest stumbling blocks from the big data ecosystem and movement in the last decade has been that we accidentally compromised SQL behavior a long time ago and never really restored it. 
The central idea behind Iceberg if I was to sum it up is that – what if we applied data engineering like database fundamentals to this table problems. What would that look like? It really looks remarkably like what we had in 1992.

Iceberg has sort of this philosophical principle of it should be invisible. And it really comes out in two ways. We don’t want to unpleasant surprises 

unpleasant surprises are things like you make a simple change to your table and then you've corrupted all of your data for all time and have to clean it up. The second one is a little more subtle. We shouldn’t have correctness bugs, we don’t want to steal people’s attention. And I think that is really the fundamental place where we’ve failed in the last ten years. Making it so that you had to care very deeply about things like file layouts, how large this table going to be in three years when you create the table and you’re just trying to get everything up and running. 

