# POC_JDBC_Updates_Batch / examples

Exemplos de inserção em lote, do submódulo [POC_JDBC_Updates_Batch](../README.md). Ambos leem a conexão de `db.properties` (url, username e password) e geram clientes com idade aleatória.

| Arquivo | O que faz |
|---|---|
| [BatchInsert.java](BatchInsert.java) | Acumula 101 inserções com `addBatch`, executa com `executeBatch` e faz um único `commit` |
| [BatchInsertWithMultipleTransactions.java](BatchInsertWithMultipleTransactions.java) | Mesmo lote de 101 inserções, mas executando o batch e fazendo `commit` em etapas ao longo do laço, com tamanho máximo de lote definido em 50 |
