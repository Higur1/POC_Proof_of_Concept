
# POC_Logging / examples / appenders

Classes que exercitam os appenders, da pasta [examples](../README.md) do módulo [POC_Logging](../../README.md). Cada classe só emite os cinco níveis (trace, debug, info, warn e error) com um logger próprio. Quem decide destino, formato e nível mínimo é a configuração em [../logback.xml](../logback.xml).

| Arquivo | O que faz |
|---|---|
| [TargetAndColors.java](TargetAndColors.java) | Logger ligado ao appender de console com `System.out` como target e cores por nível no padrão |
| [FileAppender.java](FileAppender.java) | Logger ligado ao appender de arquivo `file1`, que grava em `examples/logs/file1.log` |
| [TimestampFileAppender.java](TimestampFileAppender.java) | Logger ligado ao appender `file2`, cujo nome de arquivo leva um timestamp configurado no `logback.xml` |
| [RollingFileAppender.java](RollingFileAppender.java) | Logger do exemplo de rolling file. No `logback.xml` atual ele aponta para o appender `file2`, e o appender `rollingFile1` com `TimeBasedRollingPolicy` está definido sem logger ligado a ele |
