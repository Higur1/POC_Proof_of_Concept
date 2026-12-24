
# POC_Concepts / examples

Exemplos dos conceitos da API `java.time`, do submódulo [POC_Concepts](../README.md).

| Arquivo | O que faz |
|---|---|
| [DurationApp.java](DurationApp.java) | Cria durações com `Duration.ofHours()` e `ofMinutes()`, calcula `Duration.between()` entre dois horários e converte para segundos e minutos |
| [InstantApp.java](InstantApp.java) | Converte `OffsetDateTime` em `Instant`, lê epoch em milissegundos e segundos e volta para `OffsetDateTime` com `ofInstant()` |
| [LocalDateApp.java](LocalDateApp.java) | Cria `LocalDate` com `of()` e com `parse()`, inclusive no padrão brasileiro `dd/MM/yyyy` |
| [LocalDateTimeApp.java](LocalDateTimeApp.java) | Combina data e hora com `of()`, `atTime()` e `atDate()` e formata no padrão `dd/MM/yyyy HH:mm:ss` |
| [LocalTimeApp.java](LocalTimeApp.java) | Cria `LocalTime` com `of()`, `now()` e `parse()`, zera segundos e nanos e usa padrão `HH-mm-ss` |
| [OperationsWithLocalDateObject.java](OperationsWithLocalDateObject.java) | Mostra a imutabilidade de `LocalDate` com `withYear()`, `plusYears()`, `minusDays()`, `minus()` com `ChronoUnit` e formatação |
| [OperationsWithLocalTime.java](OperationsWithLocalTime.java) | Soma horas com `plusHours()`, subtrai minutos com `minusMinutes()` e formata com padrão `HH mm` |
| [PeriodApp.java](PeriodApp.java) | Cria `Period` com `ofYears()`, calcula `Period.between()` entre duas datas e lê o total de meses |
| [TimeZone.java](TimeZone.java) | Associa `ZoneOffset` a um `LocalDateTime` com `OffsetDateTime`, converte o offset com `withOffsetSameInstant()` e compara o instante com `isEqual()` |
| [ZonedDateTimeApp.java](ZonedDateTimeApp.java) | Associa `ZoneId.systemDefault()` com `ZonedDateTime` e converte para `Europe/Lisbon` com `withZoneSameInstant()` |
