# POC_InnerClass / examples

Exemplos de classes internas em Java, do módulo [POC_InnerClass](../README.md). Cada tipo de inner class fica em sua própria subpasta.

| Arquivo | O que faz |
|---|---|
| [regularInnerClass/Operation.java](regularInnerClass/Operation.java) | Classe externa com inner class regular privada `Sum`, que acessa os campos da externa para somar |
| [regularInnerClass/RegularInnerClass.java](regularInnerClass/RegularInnerClass.java) | Cria uma `Operation(7, 8)` e imprime o resultado de `execute()` |
| [regularInnerClassCar/Car.java](regularInnerClassCar/Car.java) | Inner classes regulares `Engine` e `Door`, com `Car.this` para diferenciar o `this` da externa |
| [regularInnerClassCar/RegularInnerClassCar.java](regularInnerClassCar/RegularInnerClassCar.java) | Acelera o carro e instancia a inner class com `car.new Door()` |
| [staticInnerClass/Operation.java](staticInnerClass/Operation.java) | Static nested class `Counter`, que acessa membro estático da externa sem instância dela |
| [staticInnerClass/StaticNested.java](staticInnerClass/StaticNested.java) | Soma com `Operation` e lê o contador via `Operation.Counter` |
| [anonymousInnerClass/Message.java](anonymousInnerClass/Message.java) | Interface `Message` com o método `get()`, implementada pelas classes anônimas |
| [anonymousInnerClass/AnonymousInnerClass.java](anonymousInnerClass/AnonymousInnerClass.java) | Duas classes anônimas implementando `Message` direto na criação do objeto |
| [anonymousInnerClass/Food.java](anonymousInnerClass/Food.java) | Classe `Food` com o método `eat()`, sobrescrito pela classe anônima |
| [anonymousInnerClass/AnonymousInnerClassFood.java](anonymousInnerClass/AnonymousInnerClassFood.java) | Classe anônima que estende `Food` e sobrescreve `eat()` |
| [anonymousInnerClass/AnonymousInnerClassComparator.java](anonymousInnerClass/AnonymousInnerClassComparator.java) | Classe anônima implementando `Comparator<Integer>` para ordenar uma lista |
| [localInnerClass/Application.java](localInnerClass/Application.java) | Classe local `Greeter` declarada dentro do método `gret`, usando variável efetivamente final |
| [localInnerClass/LocalInnerClass.java](localInnerClass/LocalInnerClass.java) | Chama `application.gret("Jon")` para executar a classe local |
