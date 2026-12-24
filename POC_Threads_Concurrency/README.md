# POC_Threads_Concurrency, Threads e Concorrência em Java

## Propósito

Estudo de programação concorrente em Java: criação e ciclo de vida de threads, sincronização, problemas clássicos de concorrência e recursos do `java.util.concurrent`.

## Estrutura

```
POC_Threads_Concurrency/
├── POC_Thread_Fundaments/
│   ├── examples/
│   └── exercises/  # GregoryPi
├── POC_Synchronized/
│   ├── examples/   # Cache, CounterConcurrency, FrogRace, PingPong,
│   │               # ProducerAndConsumerWithCallable
│   └── exercises/  # ProducerConsumerProblem, ThreadSafeAppender,
│                   # ThreadSafePrinter
└── POC_Other_Topics_Thread/
    └── examples/
```

## Submódulos

| Submódulo | Foco |
|---|---|
| [POC_Thread_Fundaments](POC_Thread_Fundaments) | Criação de threads com `Thread` e `Runnable`, `join` e contador compartilhado sem sincronização |
| [POC_Synchronized](POC_Synchronized) | `synchronized`, `wait`/`notify`, locks, semáforos, `ExecutorService`, `Callable` e `Future` |
| [POC_Other_Topics_Thread](POC_Other_Topics_Thread) | Thread daemon, `interrupt`, nome, prioridade, `yield` e `volatile` |

## Examples vs Exercises

| | `examples/` | `exercises/` |
|---|---|---|
| **O quê** | Padrões clássicos de concorrência implementados | Problemas que exigem sincronização correta |
| **Como usar** | Analisar a coordenação entre threads | Identificar e resolver race conditions |

## Como estudar

Siga a ordem: Fundaments, depois Synchronized, depois Other Topics. Concorrência é cumulativa, não pule etapas.
