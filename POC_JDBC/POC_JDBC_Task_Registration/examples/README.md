# POC_JDBC_Task_Registration / examples

Aplicação de terminal para cadastro de tarefas, do submódulo [POC_JDBC_Task_Registration](../README.md).

| Arquivo | O que faz |
|---|---|
| [TasksApp.java](TasksApp.java) | Ponto de entrada: monta a conexão e o interpretador e roda o laço de leitura de comandos |
| [UI.java](UI.java) | Lê a linha digitada, separa a ação dos parâmetros (separados por vírgula) e imprime as respostas |
| [CommandInterpreter.java](CommandInterpreter.java) | Executa cada ação (listar, inserir, apagar, atualizar e sair) chamando o `TaskDAO` e devolvendo o texto de resposta |
| [Action.java](Action.java) | Enum das ações aceitas (LIST, INSERT, DELETE, UPDATE e QUIT) e conversão a partir do texto digitado |
| [Command.java](Command.java) | Record que junta a ação e a lista de parâmetros de um comando |
| [Task.java](Task.java) | Record da tarefa, com id e descrição |
| [TaskDAO.java](TaskDAO.java) | CRUD da tabela `tasks`: listar ordenado por id, inserir retornando a chave gerada, apagar e atualizar por id |
| [InvalidCommandException.java](InvalidCommandException.java) | Exceção lançada quando a linha digitada não vira um comando válido |

## core

Infraestrutura de conexão e do padrão DAO, reaproveitada pela aplicação.

| Arquivo | O que faz |
|---|---|
| [core/ConnectionFactory.java](core/ConnectionFactory.java) | Carrega `db.properties` uma única vez e cria conexões embrulhadas em `DBConn` |
| [core/DBConn.java](core/DBConn.java) | Embrulha a `Connection`: cria `PreparedStatement` retornando chaves geradas, fecha a conexão e controla transação (begin, commit e rollback) |
| [core/DAO.java](core/DAO.java) | Classe abstrata genérica do padrão DAO, com operações padrão que lançam `UnsupportedOperationException` até serem sobrescritas |
| [core/DAOException.java](core/DAOException.java) | Exceção de runtime usada para embrulhar os erros de SQL da camada DAO |
