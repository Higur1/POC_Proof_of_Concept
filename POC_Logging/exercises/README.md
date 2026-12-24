
# POC_Logging / exercises

Exercício de logging, do módulo [POC_Logging](../README.md). A configuração que separa os destinos está em [logback.xml](logback.xml).

| Exercício | O que faz |
|---|---|
| [LoggingToDifferentDestinations](LoggingToDifferentDestinations) | `ClassA` e `ClassB` têm um método `log()` cada uma. Pelo `logback.xml`, o logger da `ClassA` vai para o console e o da `ClassB` vai para o arquivo `LoggingToDifferentDestinations/logs/file1.log`. `LogGenerate` é a classe com `main` que chama as duas |
| [logback.xml](logback.xml) | Configuração do Logback do exercício: appender de console para `ClassA` e appender de arquivo para `ClassB` |
