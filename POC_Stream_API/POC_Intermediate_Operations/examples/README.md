# POC_Intermediate_Operations / examples

Exemplos de operações intermediárias da Stream API, do submódulo [POC_Intermediate_Operations](../README.md).

| Arquivo | O que faz |
|---|---|
| [Student.java](Student.java) | Record de apoio com nome, ano de nascimento e notas, com uma lista fixa de cinco alunos usada pelos exemplos |
| [FilterStream.java](FilterStream.java) | Filtra alunos nascidos a partir de 2005 e, achatando as listas de notas, filtra as notas a partir de 7.0 |
| [MapStream.java](MapStream.java) | Mapeia os alunos para os anos de nascimento e converte para um array de `int` com `mapToInt` |
| [FlatMapStream.java](FlatMapStream.java) | Achata as listas de notas de todos os alunos em uma única lista com `flatMap` |
| [DistinctStream.java](DistinctStream.java) | Achata as notas dos alunos e remove as repetidas com `distinct` |
| [SortedStream.java](SortedStream.java) | Ordena os nomes dos alunos com `sorted` |
| [LimitStream.java](LimitStream.java) | Ordena os nomes dos alunos e fica só com os dois primeiros usando `limit` |
| [PeekStream.java](PeekStream.java) | Usa `peek` para imprimir cada etapa da pipeline até calcular a média de todas as notas |
| [BoxedStream.java](BoxedStream.java) | Converte uma lista para `IntStream` com `mapToInt` e de volta para `Stream<Integer>` com `boxed` |
