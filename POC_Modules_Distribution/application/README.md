
# application

Módulo consumidor principal do [POC_Modules_Distribution](../README.md). Depende só do contrato do módulo [security](../security) e descobre a implementação em tempo de execução com `ServiceLoader`.

## Arquivos

| Arquivo | O que faz |
|---|---|
| [src/module-info.java](src/module-info.java) | Declara o módulo `application`, com `requires security` e `uses SecurityManager` |
| [src/br/com/myapplication/application/Main.java](src/br/com/myapplication/application/Main.java) | Classe com `main`: carrega o `SecurityManager` via `ServiceLoader`, chama `authenticate()` e imprime o resultado |
