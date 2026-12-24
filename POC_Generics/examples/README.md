# POC_Generics / examples

Exemplos de generics em Java, do módulo [POC_Generics](../README.md).

| Arquivo | O que faz |
|---|---|
| [Holder.java](Holder.java) | Classe sem generics, guarda um `Object` e exige cast na leitura |
| [GenericObj.java](GenericObj.java) | Usa `Holder` com `String` e `Integer`, fazendo cast manual |
| [HolderGenerics.java](HolderGenerics.java) | Classe genérica `HolderGenerics<T>`, com comentário sobre type erasure |
| [GenericT.java](GenericT.java) | Usa `HolderGenerics` tipado, sem cast, e mostra o erro ao misturar tipos |
| [Buffer.java](Buffer.java) | Fila genérica `Buffer<T>` sobre `LinkedList`, com método genérico `transform` que converte `T` em `K` |
| [GenericBuffer.java](GenericBuffer.java) | Usa `Buffer<String>` e `Buffer<Boolean>`, removendo elementos até esvaziar |
| [BufferTransform.java](BufferTransform.java) | Transforma um `Buffer<Integer>` em `Buffer<String>` com `transform` |
| [Vehicle.java](Vehicle.java) | Classe abstrata `Vehicle` com as subclasses internas `Bus` e `Car`, base dos exemplos de wildcard |
| [DriveVehicleProblem.java](DriveVehicleProblem.java) | O problema: `List<Vehicle>` não aceita `List<Vehicle.Car>` |
| [DriveVehicleSolution.java](DriveVehicleSolution.java) | A solução com wildcard `List<? extends Vehicle>` |
| [ExtendsRules.java](ExtendsRules.java) | Com `? extends`, não dá para adicionar elementos, mas dá para remover |
| [WildcardObject.java](WildcardObject.java) | `List<? extends Object>` e `List<?>` como sinônimos |
| [WildcardObjectSuper.java](WildcardObjectSuper.java) | Comparação entre `? extends` (upper bound) e `? super` (lower bound), que permite adicionar |
