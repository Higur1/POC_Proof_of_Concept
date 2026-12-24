# POC_JDBC_Fundaments / examples

Exemplos dos fundamentos de JDBC, do submódulo [POC_JDBC_Fundaments](../README.md). Todos leem a conexão de `db.properties` (url, username e password).

| Arquivo | O que faz |
|---|---|
| [TestConn.java](TestConn.java) | Abre uma conexão com `DriverManager`, imprime a confirmação e fecha |
| [InsertCustomers.java](InsertCustomers.java) | Insere um cliente com `PreparedStatement` e parâmetros (a versão com `Statement` fica comentada) |
| [SelectCustomers.java](SelectCustomers.java) | Lista os clientes ordenados por nome, lendo o `ResultSet` |
| [UpdateCustomers.java](UpdateCustomers.java) | Prepara um `UPDATE` de nome por id com `PreparedStatement` (a versão com `Statement` fica comentada) |
| [DeleteCustomers.java](DeleteCustomers.java) | Prepara um `DELETE` por id com `PreparedStatement` (a versão com `Statement` fica comentada) |
| [CountCostumers.java](CountCostumers.java) | Conta os clientes com `SELECT COUNT(*)` e imprime o total |
