# POC_Terminal_Operations / examples

Exemplos de operações terminais da Stream API, do submódulo [POC_Terminal_Operations](../README.md).

| Arquivo | O que faz |
|---|---|
| [Item.java](Item.java) | Record de apoio com nome e preço, com uma lista fixa de seis itens usada pelos exemplos |
| [Collect.java](Collect.java) | Coleta os itens em lista, lista imutável, conjunto sem duplicados e conjunto imutável |
| [CollectConcatStringJoining.java](CollectConcatStringJoining.java) | Junta os nomes dos itens em uma String com `Collectors.joining`, usando delimitador, prefixo e sufixo |
| [CollectGroupingBy.java](CollectGroupingBy.java) | Agrupa os itens pela primeira letra do nome, contando, somando os preços e pegando o item de maior preço de cada grupo |
| [CollectMaps.java](CollectMaps.java) | Coleta os itens em um mapa de nome para preço com `Collectors.toMap` |
| [CollectPartition.java](CollectPartition.java) | Particiona os itens entre preço a partir de 5 e abaixo de 5 com `Collectors.partitioningBy` |
| [CountMinMaxAvg.java](CountMinMaxAvg.java) | Mostra a quantidade de itens e o maior, o menor e a média dos preços |
| [FindFirst.java](FindFirst.java) | Filtra os itens com preço a partir de 11 e pega o primeiro com `findFirst` |
| [ForEachOperation.java](ForEachOperation.java) | Imprime os itens com `forEach` direto na lista, sem abrir stream |
| [Match.java](Match.java) | Verifica com `anyMatch` se algum nome de item começa com a letra C |
| [Reduce.java](Reduce.java) | Soma os preços e concatena os nomes dos itens usando `reduce` |
