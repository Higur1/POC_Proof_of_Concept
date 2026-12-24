# POC_Lambda_Optional / examples

Exemplos de `Optional` com lambdas, do submódulo [POC_Lambda_Optional](../README.md).

| Arquivo | O que faz |
|---|---|
| [LambdaOptional.java](LambdaOptional.java) | Busca nome por id e usa `ifPresent` com lambda, no lugar de `isPresent` e `get` |
| [LambdaOptionalIfPresentOrElse.java](LambdaOptionalIfPresentOrElse.java) | `ifPresentOrElse` imprimindo o nome ou aviso de id não encontrado |
| [LambdaOptionalElse.java](LambdaOptionalElse.java) | `orElse`, `orElseGet` e `orElseThrow` quando o id não existe |
| [LambdaOptionalOrElseOrElseGet.java](LambdaOptionalOrElseOrElseGet.java) | Diferença entre `orElse`, que sempre avalia o valor, e `orElseGet`, que só avalia se estiver vazio |
| [LambdaOptionalMap.java](LambdaOptionalMap.java) | `map` com `String::length` e `orElse` com zero quando não encontra |
| [LambdaOptionalFilter.java](LambdaOptionalFilter.java) | `filter` mantendo só nome que começa com R, com `ifPresentOrElse` |
| [LambdaHowNotUseOptional.java](LambdaHowNotUseOptional.java) | Usos a evitar: `Optional` como atributo, como parâmetro e retornando nulo |
| [People.java](People.java) | Classe de apoio dos exemplos, busca nome por id retornando `Optional` |
