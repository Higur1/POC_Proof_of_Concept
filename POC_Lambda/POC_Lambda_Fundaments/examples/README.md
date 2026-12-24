# POC_Lambda_Fundaments / examples

Exemplos de fundamentos de lambdas, do submódulo [POC_Lambda_Fundaments](../README.md).

| Arquivo | O que faz |
|---|---|
| [LambdaFundaments.java](LambdaFundaments.java) | Classe anônima e lambda implementando `Operation`, com soma, multiplicação e divisão |
| [TextProviderApp.java](TextProviderApp.java) | Lambdas sem parâmetro, com um parâmetro e com bloco, usando `TextProvider` e `TextTransform` |
| [LambdaMethodReference.java](LambdaMethodReference.java) | Method reference `String::toUpperCase` no lugar da lambda |
| [LambdaNumberTransformer.java](LambdaNumberTransformer.java) | Method reference `String::valueOf` convertendo número em texto |
| [LambdaPersonCreator/LambdaCreator.java](LambdaPersonCreator/LambdaCreator.java) | Criação de `Person` com lambda e com method reference de construtor `Person::new` |
| [ClosureFundaments.java](ClosureFundaments.java) | Closure capturando variável local, que precisa ser final ou efetivamente final |
| [ClosureCalculator.java](ClosureCalculator.java) | Executa `Calculator`, mostrando closure sobre atributo da classe |
| [ClosureNumberProvider.java](ClosureNumberProvider.java) | Closure sobre cópia final do atributo, fixando o valor na definição |
| [Operation.java](Operation.java) | Interface funcional de apoio, operação com dois números |
| [TextProvider.java](TextProvider.java) | Interface funcional de apoio, fornece um texto sem parâmetro |
| [TextTransform.java](TextTransform.java) | Interface funcional de apoio, transforma um texto em outro |
| [NumberTransformer.java](NumberTransformer.java) | Interface funcional de apoio de `LambdaNumberTransformer`, converte número em texto |
| [Calculator.java](Calculator.java) | Classe de apoio de `ClosureCalculator`, lambda usando atributo que muda antes da execução |
| [NumberProvider.java](NumberProvider.java) | Classe de apoio de `ClosureNumberProvider`, fornece lambda que captura cópia final do atributo |
| [LambdaPersonCreator/LambdaPersonCreator.java](LambdaPersonCreator/LambdaPersonCreator.java) | Interface funcional de apoio de `LambdaCreator`, cria um `Person` a partir do nome |
| [LambdaPersonCreator/Person.java](LambdaPersonCreator/Person.java) | Record de apoio de `LambdaCreator`, pessoa com nome |
