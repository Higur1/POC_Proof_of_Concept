# POC_JDBC_Metadata / examples

Exemplos de metadados do banco, do submódulo [POC_JDBC_Metadata](../README.md). Todos leem a conexão de `db.properties` (url, username e password).

| Arquivo | O que faz |
|---|---|
| [Metadata.java](Metadata.java) | Lista os nomes das tabelas com `DatabaseMetaData.getTables` |
| [MetadataTableColumns.java](MetadataTableColumns.java) | Lista as colunas da tabela `customers` com nome, tamanho, tipo, nulidade e auto incremento |
| [MetadataSelectAll.java](MetadataSelectAll.java) | Descobre as colunas de `customers` pelos metadados e imprime todos os registros alinhados por coluna |
