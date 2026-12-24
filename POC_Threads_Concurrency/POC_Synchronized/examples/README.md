# POC_Synchronized / examples

Exemplos de sincronização e `java.util.concurrent` em Java, do submódulo [POC_Synchronized](../README.md).

| Arquivo | O que faz |
|---|---|
| [SynchronizedCounter.java](SynchronizedCounter.java) | Três threads incrementando um contador compartilhado 10 vezes cada dentro de bloco `synchronized` em um monitor estático |
| [AtomicCounter.java](AtomicCounter.java) | Pool fixo de 15 threads com 15 tarefas incrementando um `AtomicInteger` 100 vezes cada, aguardando todas com `Future.get` |
| [SemaphoreExample.java](SemaphoreExample.java) | Semáforo de 1 permissão protegendo o incremento de um contador por 10 threads, com `CountDownLatch` esperando todas terminarem |
| [SemaphoreCarExample.java](SemaphoreCarExample.java) | Semáforo de 3 permissões limitando quantos dos 10 carros passam pela vistoria na fronteira ao mesmo tempo |
| [ExecutorsThread.java](ExecutorsThread.java) | Criação dos tipos de `ExecutorService` (`newSingleThreadExecutor`, `newFixedThreadPool` e `newCachedThreadPool`) e submissão de uma tarefa simples ao executor de thread única |
| [ScheduledExecutors.java](ScheduledExecutors.java) | `ScheduledExecutorService` executando tarefa de 2 segundos com `shutdown` e `awaitTermination`, repetido com try-with-resources, com exemplos comentados de `schedule` e `scheduleWithFixedDelay` |
| [StringJoinerRunnable.java](StringJoinerRunnable.java) | Classe de apoio que implementa `Runnable`, junta uma lista de strings e expõe o resultado por `getResult` |
| [StringJoinerCallable.java](StringJoinerCallable.java) | Classe de apoio que implementa `Callable<String>` e retorna a lista de strings juntada |
| [FutureStringJoiner.java](FutureStringJoiner.java) | Compara `Runnable` e `Callable` submetidos a um executor, obtendo o resultado com `Future.get` e tratando o erro de uma tarefa que recebe lista nula |
| [FutureTaskInformation.java](FutureTaskInformation.java) | `FutureTask` envolvendo um `StringJoinerCallable`, submetida a um executor de thread única e lida com `get` |
| [Cache/Cache.java](Cache/Cache.java) | Cache singleton sobre `HashMap`, com `ReentrantReadWriteLock` separando leitura (`readLock`) de escrita (`writeLock`) |
| [Cache/CacheUse.java](Cache/CacheUse.java) | `main` que grava três propriedades no `Cache` singleton e lê os valores de volta |
| [Cache/CacheWithConcurrentMap.java](Cache/CacheWithConcurrentMap.java) | Versão do cache singleton usando `ConcurrentHashMap`, sem lock explícito nos métodos de leitura e escrita |
| [CounterConcurrency/CounterTask.java](CounterConcurrency/CounterTask.java) | Tarefa `Callable<Integer>` que incrementa um contador compartilhado protegida por `ReentrantLock` |
| [CounterConcurrency/CounterThread.java](CounterConcurrency/CounterThread.java) | `main` que submete 100 `FutureTask` sobre o mesmo `CounterTask` a um pool de 10 threads e imprime cada resultado |
| [FrogRace/Frog.java](FrogRace/Frog.java) | Classe de apoio que estende `Thread`: o sapo pula distâncias aleatórias, descansa entre pulos e registra a posição de chegada em bloco `synchronized` |
| [FrogRace/FrogRace.java](FrogRace/FrogRace.java) | `main` que cria e inicia 5 sapos em uma corrida de 500 cm |
| [PingPong/PingPongGame.java](PingPong/PingPongGame.java) | Jogo com métodos `synchronized` usando `wait` e `notify` para alternar Ping e Pong, com o `main` iniciando os dois jogadores e esperando com `join` |
| [PingPong/PingPlayer.java](PingPong/PingPlayer.java) | Classe de apoio `Runnable` que chama `playPing` 10 vezes, com pausa de 500 ms entre as jogadas |
| [PingPong/PongPlayer.java](PingPong/PongPlayer.java) | Classe de apoio `Runnable` que chama `playPong` 10 vezes, com pausa de 500 ms entre as jogadas |
| [ProducerAndConsumerWithCallable/ItemsQueue.java](ProducerAndConsumerWithCallable/ItemsQueue.java) | Fila limitada com `ReentrantLock` e `Condition`: produtor espera com `await` quando a fila está cheia e consumidor espera quando está vazia, acordando os demais com `signalAll` |
| [ProducerAndConsumerWithCallable/Producer.java](ProducerAndConsumerWithCallable/Producer.java) | Classe de apoio `Callable<Void>` que produz números em loop infinito na fila compartilhada, com pausa de 300 ms |
| [ProducerAndConsumerWithCallable/Consumer.java](ProducerAndConsumerWithCallable/Consumer.java) | Classe de apoio `Callable<Void>` que consome da fila compartilhada em loop infinito, com pausa de 300 ms |
| [ProducerAndConsumerWithCallable/ProducerAndConsumer.java](ProducerAndConsumerWithCallable/ProducerAndConsumer.java) | `main` que cria a fila de tamanho 10 e submete produtores e consumidores a um pool fixo de threads |
