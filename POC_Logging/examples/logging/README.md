
# POC_Logging / examples / logging

Exemplos de loggers e níveis, da pasta [examples](../README.md) do módulo [POC_Logging](../../README.md). A configuração de nível e destino de cada logger está em [../logback.xml](../logback.xml).

| Arquivo | O que faz |
|---|---|
| [FirstLogger.java](FirstLogger.java) | Primeiro logger com `LoggerFactory.getLogger()`, emitindo mensagens de info e debug |
| [LoggerLevels.java](LoggerLevels.java) | Emite uma mensagem em cada nível: trace, debug, info, warn e error |
| [HierarchyLogger.java](HierarchyLogger.java) | Usa o logger `x.y` para mostrar a hierarquia de loggers e o efeito de `additivity` configurado no `logback.xml` |
| [RootLogger.java](RootLogger.java) | Emite os cinco níveis com um logger que herda nível e appender do logger raiz |
| [ParameterLogger.java](ParameterLogger.java) | Mostra a forma certa de logar valores, com placeholders `{}` em vez de concatenação de strings |
| [DetectLogLevel.java](DetectLogLevel.java) | Verifica se o nível está habilitado com `isInfoEnabled()` e `isEnabledForLevel()` antes de calcular a mensagem |
| [ErrorLogger.java](ErrorLogger.java) | Loga uma exceção capturada com `LOGGER.error(mensagem, excecao)`, incluindo a stack trace |
