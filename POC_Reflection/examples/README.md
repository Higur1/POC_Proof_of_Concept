# POC_Reflection / examples

Exemplos da Reflection API, do módulo [POC_Reflection](../README.md).

| Arquivo | O que faz |
|---|---|
| [FirstReflection.java](FirstReflection.java) | Primeiros passos com `Class`: nome completo, pacote, nome simples, métodos da classe e `getClass()` com wildcard |

## injection

Injeção de valores em campos anotados, feita com reflexão.

| Arquivo | O que faz |
|---|---|
| [injection/Inject.java](injection/Inject.java) | Anotação de campo, retida em runtime, que marca o que deve ser injetado |
| [injection/Objects.java](injection/Objects.java) | Métodos estáticos que fornecem os valores injetáveis: `pi`, `min` e `max` |
| [injection/Factory.java](injection/Factory.java) | Cria a instância pelo construtor sem argumentos e preenche os campos `@Inject` chamando o método de mesmo nome em `Objects` |
| [injection/Circle.java](injection/Circle.java) | Círculo com o campo `pi` injetado, usado no cálculo da superfície |
| [injection/RandomGenerator.java](injection/RandomGenerator.java) | Gerador de números aleatórios com os campos `min` e `max` injetados |
| [injection/InjectionInitReflection.java](injection/InjectionInitReflection.java) | Demonstra a injeção criando o círculo e o gerador pela `Factory` e usando os dois |

## reflectionAttribute

Inspeção e escrita de atributos, e criação de objetos pelo construtor.

| Arquivo | O que faz |
|---|---|
| [reflectionAttribute/Person.java](reflectionAttribute/Person.java) | Classe de exemplo com os campos privados `id` e `name` |
| [reflectionAttribute/listAttributesWithReflection.java](reflectionAttribute/listAttributesWithReflection.java) | Lista nome, tipo, visibilidade e valor de cada campo declarado de uma `Person` |
| [reflectionAttribute/MainPerson.java](reflectionAttribute/MainPerson.java) | Preenche os campos privados de uma `Person` vazia via reflexão, sem usar construtor nem setters |
| [reflectionAttribute/ConstructorsReflection.java](reflectionAttribute/ConstructorsReflection.java) | Cria várias `Person` chamando o construtor com parâmetros via reflexão, a partir de um mapa de id para nome |

## reflectionObject

Criação de objetos pelo nome da classe e chamada de métodos de inicialização.

| Arquivo | O que faz |
|---|---|
| [reflectionObject/Animal.java](reflectionObject/Animal.java) | Interface com o método `speak` |
| [reflectionObject/Cat.java](reflectionObject/Cat.java) | Implementação com `speak` e métodos de setup anotados com `@OnCreated`, um deles privado |
| [reflectionObject/Dog.java](reflectionObject/Dog.java) | Implementação com `speak` e método `afterConstructor`, sem anotação |
| [reflectionObject/reflecton/OnCreated.java](reflectionObject/reflecton/OnCreated.java) | Anotação de método, retida em runtime, que marca métodos a chamar logo após a criação |
| [reflectionObject/Factory.java](reflectionObject/Factory.java) | Cria o animal pelo nome da classe com `Class.forName`, chama `afterConstructor` se existir e invoca os métodos `@OnCreated`, inclusive privados |
| [reflectionObject/AnimalMain.java](reflectionObject/AnimalMain.java) | Compara a criação normal de um `Cat` com a criação pelo construtor via reflexão |
| [reflectionObject/FactoryReflection.java](reflectionObject/FactoryReflection.java) | Cria `Cat` e `Dog` pela `Factory` usando o nome completo da classe e chama `speak` |
