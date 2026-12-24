# POC_Internationalization / examples

Exemplos de internacionalização em Java, do módulo [POC_Internationalization](../README.md).

| Arquivo | O que faz |
|---|---|
| [LocaleObject.java](LocaleObject.java) | Formas de criar um `Locale`, locale padrão e listas de países e idiomas ISO |
| [SettingDefaultLocale.java](SettingDefaultLocale.java) | Imprime o locale padrão e comenta como defini-lo por opções da JVM (`-Duser.language` e `-Duser.country`) |
| [FormattingNumbers.java](FormattingNumbers.java) | Formata número e moeda com `NumberFormat` em pt_BR e en_US |
| [FormattingDateTime.java](FormattingDateTime.java) | Formata data e hora com `DateTimeFormatter` localizado em pt_BR |
| [ResourceBundleInformation.java](ResourceBundleInformation.java) | Carrega o bundle `Messages` em pt_BR e lê a chave `msg` |
| [ListResourceBundleInformation.java](ListResourceBundleInformation.java) | Carrega o bundle `Messages` em fr_CA, resolvido pela classe `Messages_fr_CA` |
| [Messages_fr_CA.java](Messages_fr_CA.java) | `ListResourceBundle` em francês canadense, com as chaves `msg` e `greetings` no código |
| [BundleFileLoadingOrder.java](BundleFileLoadingOrder.java) | Ordem de busca do bundle quando o locale pedido (fr_FR) não existe, caindo para o locale padrão |
| [FormattingMessages.java](FormattingMessages.java) | Formata a frase do bundle com `MessageFormat`, preenchendo quantidade e valor em moeda |
| [Messages.properties](Messages.properties) | Bundle padrão, com as chaves `msg` e `greetings` |
| [Messages_pt_BR.properties](Messages_pt_BR.properties) | Bundle em português do Brasil, incluindo a `sentence` com placeholders de número e moeda |
| [Messages_en_GB.properties](Messages_en_GB.properties) | Bundle em inglês britânico, incluindo a `sentence` com placeholders de número e moeda |
