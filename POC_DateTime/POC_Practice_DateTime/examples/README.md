
# POC_Practice_DateTime / examples

Exemplos práticos da API `java.time`, do submódulo [POC_Practice_DateTime](../README.md).

| Arquivo | O que faz |
|---|---|
| [ChronoUnitApp.java](ChronoUnitApp.java) | Calcula diferenças em dias e meses com `ChronoUnit.between()` e soma horas com `addTo()` |
| [DayOfWeekApp.java](DayOfWeekApp.java) | Lê o valor numérico de um `DayOfWeek`, cria um dia com `DayOfWeek.of()` e avança com `plus()` |
| [InRangeApp.java](InRangeApp.java) | Verifica se o instante atual está dentro de um intervalo de `OffsetDateTime` em UTC |
| [IsEqualsApp.java](IsEqualsApp.java) | Compara `equals()` (data, hora e offset) com `isEqual()` (só o instante) em `OffsetDateTime` |
| [TruncateApp.java](TruncateApp.java) | Trunca o horário atual de `America/Sao_Paulo` para segundos com `truncatedTo()` |
| [YearMonthApp.java](YearMonthApp.java) | Cria um `YearMonth`, troca o ano com `withYear()` e formata no padrão `MM/yyyy` |
