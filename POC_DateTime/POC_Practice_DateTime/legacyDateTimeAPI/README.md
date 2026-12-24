
# POC_Practice_DateTime / legacyDateTimeAPI

Exemplos da API legada de data e hora, do submódulo [POC_Practice_DateTime](../README.md). Serve para entender código antigo e a interoperabilidade com a API moderna.

| Arquivo | O que faz |
|---|---|
| [DateAndInstantApp.java](DateAndInstantApp.java) | Converte `LocalDateTime` em `Instant`, `Instant` em `Date`, sincroniza com `Calendar` e volta de `Date` para `Instant` |
| [DateApp.java](DateApp.java) | Obtém o timestamp atual em milissegundos desde a época Unix com `Date.getTime()` |
| [DateFormatApp.java](DateFormatApp.java) | Formata e faz parse de `Date` com `SimpleDateFormat` no padrão `dd/MM/yyyy HH:mm:ss`, com data montada via `Calendar` |
