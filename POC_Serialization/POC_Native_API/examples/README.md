# POC_Native_API / examples

Exemplos de serialização binária nativa em Java, do submódulo [POC_Native_API](../README.md).

| Arquivo | O que faz |
|---|---|
| [Client.java](Client.java) | Classe `Serializable` com `serialVersionUID` manual e campo `document` marcado como `transient` |
| [SerializingIntoFile.java](SerializingIntoFile.java) | Serializa um `Client` para `file.bin` com `ObjectOutputStream` |
| [Deserialization.java](Deserialization.java) | Lê um `Client` de `file.bin` com `ObjectInputStream`, sem chamar o construtor |
| [SerializationUtils.java](SerializationUtils.java) | Utilitário genérico com `toFile` e `fromFile` para gravar e ler objetos serializados |
| [UsingSerializationUtils.java](UsingSerializationUtils.java) | Grava e relê um `Client` usando `SerializationUtils` e imprime o objeto relido |
| [SerialVersionUID.java](SerialVersionUID.java) | Grava e relê um `Client` em `file.bin` usando `SerializationUtils` |
| [file.bin](file.bin) | Arquivo binário gerado e lido pelos exemplos de serialização nativa |
