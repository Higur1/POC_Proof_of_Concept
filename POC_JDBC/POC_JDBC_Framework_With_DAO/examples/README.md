# POC_JDBC_Framework_With_DAO / examples

Exemplos do padrão DAO aplicado a clientes e telefones, do submódulo [POC_JDBC_Framework_With_DAO](../README.md).

| Arquivo | O que faz |
|---|---|
| [TestDAOConn.java](TestDAOConn.java) | Testa a conexão obtida da `ConnectionFactory` com import estático e try with resources (formas anteriores ficam comentadas) |

## applications

| Arquivo | O que faz |
|---|---|
| [applications/Customer.java](applications/Customer.java) | Record do cliente, com id, nome, email e idade |
| [applications/CustomerDAO.java](applications/CustomerDAO.java) | Insere cliente retornando a chave gerada, lista todos e apaga por id, montando o objeto a partir do `ResultSet` |
| [applications/Phone.java](applications/Phone.java) | Record do telefone, com id, id do cliente, descrição e número |
| [applications/PhoneDAO.java](applications/PhoneDAO.java) | Insere telefone retornando a chave gerada |
| [applications/ProcessCustomers.java](applications/ProcessCustomers.java) | Lista os clientes e apaga o de id 255 usando o `CustomerDAO` (a chamada de inserção fica comentada) |
| [applications/ProcessCustomerWithPhone.java](applications/ProcessCustomerWithPhone.java) | Insere uma cliente e o telefone dela dentro de uma transação, com `commit` ao final |

## core

Infraestrutura de conexão e do padrão DAO, reaproveitada pelas aplicações.

| Arquivo | O que faz |
|---|---|
| [core/ConnectionFactory.java](core/ConnectionFactory.java) | Carrega `db.properties` uma única vez e cria conexões embrulhadas em `DBConn` |
| [core/DBConn.java](core/DBConn.java) | Embrulha a `Connection`: cria `PreparedStatement` retornando chaves geradas, fecha a conexão e controla transação (begin, commit e rollback) |
| [core/DAO.java](core/DAO.java) | Classe abstrata genérica do padrão DAO, com operações padrão que lançam `UnsupportedOperationException` até serem sobrescritas |
| [core/DAOException.java](core/DAOException.java) | Exceção de runtime usada para embrulhar os erros de SQL da camada DAO |
