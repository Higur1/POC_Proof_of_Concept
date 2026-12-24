# POC_Synchronized / exercises

Exercícios de sincronização, do submódulo [POC_Synchronized](../README.md).

| Exercício | O que faz |
|---|---|
| [ProducerConsumerProblem](ProducerConsumerProblem) | Problema clássico produtor e consumidor com fila limitada de tamanho 10 compartilhada entre 2 produtores e 3 consumidores, coordenados com `synchronized` na fila, `wait` quando ela está cheia ou vazia e `notifyAll` após produzir ou consumir |
| [ThreadSafeAppender](ThreadSafeAppender) | Classe `Appender` que acrescenta caracteres a um `StringBuilder` com `ReentrantReadWriteLock` (escrita no `append`, leitura no `toString`), chamada por 10 threads que acrescentam as letras de A a J antes de imprimir a string final |
| [ThreadSafePrinter](ThreadSafePrinter) | Impressora compartilhada em que `printDocument` usa `ReentrantLock` para imprimir um documento por vez, com 10 documentos submetidos a um pool de threads e tempo de impressão aleatório |
