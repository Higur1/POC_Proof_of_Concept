
# POC_Logging / examples

Exemplos de logging com SLF4J e Logback, do módulo [POC_Logging](../README.md). O comportamento de cada classe (nível, destino e formato) vem da configuração em [logback.xml](logback.xml), que define os appenders de console e de arquivo e o logger de cada exemplo.

## Subpastas

| Pasta | O que tem |
|---|---|
| [logging](logging) | Criação de loggers, níveis, hierarquia, parâmetros e log de erro |
| [appenders](appenders) | Classes que emitem os cinco níveis para exercitar cada appender configurado no `logback.xml` |
| [logs](logs) | Arquivos de log gerados pelos appenders de arquivo |

## Arquivos

| Arquivo | O que faz |
|---|---|
| [logback.xml](logback.xml) | Configuração do Logback: appenders de console (com cor e target), de arquivo, de arquivo com timestamp e rolling, além do nível e do destino de cada logger |

Observação: no `logback.xml` atual, o logger `RollingFileAppender` aponta para o appender `file2`. O appender `rollingFile1`, com `TimeBasedRollingPolicy`, está definido no arquivo, mas nenhum logger referencia ele.
