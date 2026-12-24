# POC_JDBC_Transactions / examples

Exemplo de transação em JDBC, do submódulo [POC_JDBC_Transactions](../README.md). A conexão é lida de `db.properties` (url, username e password).

| Arquivo | O que faz |
|---|---|
| [MultipleInserts.java](MultipleInserts.java) | Insere uma cliente e o telefone dela na mesma transação, usando a chave gerada, com `commit` no sucesso e `rollback` no erro |
