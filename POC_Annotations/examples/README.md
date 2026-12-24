# POC_Annotations / examples

Exemplos de anotações customizadas em Java, do módulo [POC_Annotations](../README.md).

| Arquivo | O que faz |
|---|---|
| [Book.java](Book.java) | Classe anotada com `@Item`, `@Id`, `@MaxLength`, `@Role` repetida e `@Date` nos campos e getters |
| [BookMain.java](BookMain.java) | Cria um `Book` e chama `getId()` |
| [FictionBook.java](FictionBook.java) | Subclasse de `Book`, usada para testar herança de anotação |
| [Item.java](Item.java) | Anotação `@Item` com `@Retention(RUNTIME)` e `@Inherited` |
| [Id.java](Id.java) | Anotação `@Id` com `@Target` para campo e método, e `@Documented` |
| [MaxLength.java](MaxLength.java) | Anotação `@MaxLength` com atributo `value` e retenção em runtime |
| [Date.java](Date.java) | Anotação `@Date` com atributo `format` e `enabled` com valor padrão `true` |
| [Role.java](Role.java) | Anotação `@Role` repetível, com `@Repeatable(Roles.class)` e alvo em método |
| [Roles.java](Roles.java) | Anotação contêiner `@Roles`, que agrupa vários `@Role` |
| [TargetInformation.java](TargetInformation.java) | `@Target` limitando a anotação a campos e métodos |
| [RetentionPolicyInformation.java](RetentionPolicyInformation.java) | `@Retention(RUNTIME)` e, comentadas, as opções `CLASS` e `SOURCE` |
| [DocumentedInformation.java](DocumentedInformation.java) | `@Documented`, que expõe a anotação na documentação gerada |
| [InheritedInformation.java](InheritedInformation.java) | `@Inherited`, que faz a subclasse herdar a anotação da classe pai |
| [InheritedAnnotations.java](InheritedAnnotations.java) | Lê `@Item` de `Book` e de `FictionBook` com Reflection, mostrando a herança da anotação |
| [SearchForAnnotationWithReflection.java](SearchForAnnotationWithReflection.java) | Busca anotações da classe e do campo `title` com Reflection e lê o valor de `@MaxLength` |
