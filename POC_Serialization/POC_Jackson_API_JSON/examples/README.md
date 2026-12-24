# POC_Jackson_API_JSON / examples

Exemplos de serialização JSON com Jackson, do submódulo [POC_Jackson_API_JSON](../README.md).

| Arquivo | O que faz |
|---|---|
| [JsonUtils.java](JsonUtils.java) | Centraliza a criação do `ObjectMapper`, com `JavaTimeModule`, indentação, omissão de nulos e visibilidade de todos os campos |
| [Item.java](Item.java) | Record de apoio com `id` e `name`, usado na serialização de lista |
| [SerializationItem.java](SerializationItem.java) | Serializa uma lista de `Item` para String JSON e para o arquivo `items.json` |
| [items.json](items.json) | JSON com a lista de itens gravada por `SerializationItem` |
| [Client.java](Client.java) | Classe de apoio com `id`, `name`, `birthDate` e `document`, com getters para a serialização |
| [SerializationJSON.java](SerializationJSON.java) | Serializa um `Client` para String JSON com `ObjectMapper` e `JavaTimeModule` |
| [client.json](client.json) | JSON de exemplo com `id`, `name`, `birthDate` e `document` de um cliente |
| [Birthday.java](Birthday.java) | Classe de apoio com campos privados, campo público, getters e construtor vazio para desserializar |
| [BirthdaySerialize.java](BirthdaySerialize.java) | Serializa um `Birthday` para JSON e desserializa uma String JSON de volta para `Birthday` |
| [Car.java](Car.java) | Classe de apoio com `@JsonFormat` na data, `@JsonProperty` renomeando o modelo do motor e `@JsonIgnore` na potência |
| [ExampleUseCar.java](ExampleUseCar.java) | Serializa um `Car` com indentação para o arquivo `car.json` |
| [car.json](car.json) | JSON do carro gravado por `ExampleUseCar`, sem a marca nula e sem a potência ignorada |
| [DeserializationJson.java](DeserializationJson.java) | Desserializa JSON de intervalo para um record `Range`, para `Map` e para `Map<String, Integer>` com `TypeReference` |
| [DeserializationJsonArchive.java](DeserializationJsonArchive.java) | Lê o arquivo `letters.json` e desserializa para um array de `String` |
| [letters.json](letters.json) | JSON com um array de letras, lido por `DeserializationJsonArchive` |
| [CustomSerializer.java](CustomSerializer.java) | Serializer customizado que grava um `Range` no formato `{"range": "1..10"}` |
| [CustomDeserializer.java](CustomDeserializer.java) | Deserializer customizado que lê `randomConfig.json` e converte o texto `5..10` em um `Range` |
| [randomConfig.json](randomConfig.json) | JSON com o intervalo em texto, lido por `CustomDeserializer` |
