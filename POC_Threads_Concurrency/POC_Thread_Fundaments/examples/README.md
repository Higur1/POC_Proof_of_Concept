# POC_Thread_Fundaments / examples

Exemplos de fundamentos de threads em Java, do submódulo [POC_Thread_Fundaments](../README.md).

| Arquivo | O que faz |
|---|---|
| [CreateThread.java](CreateThread.java) | Formas de criar thread: classe que implementa `Runnable`, lambda e criação direta com `new Thread(...).start()`, com a forma que estende `Thread` comentada |
| [CounterThread.java](CounterThread.java) | Duas threads executando o mesmo `Runnable`, cada uma contando de 0 a 9 com pausa de 100 ms |
| [JoinThread.java](JoinThread.java) | Duas threads compartilhando um contador até 10, com `join` esperando as duas terminarem antes de imprimir o fim |
| [InconsistentCounter.java](InconsistentCounter.java) | Cinco threads incrementando o mesmo contador 100 vezes cada, sem sincronização, mostrando o total inconsistente ao final |
