# POC_Other_Topics_Thread / examples

Exemplos de outros tópicos de threads em Java, do submódulo [POC_Other_Topics_Thread](../README.md).

| Arquivo | O que faz |
|---|---|
| [DaemonThread.java](DaemonThread.java) | Thread daemon em loop imprimindo "Ping!" a cada 2 segundos, encerrada junto com a thread principal após 5 segundos |
| [Interrupt.java](Interrupt.java) | Thread em loop com `sleep` interrompida pela principal após 5 segundos com `interrupt`, tratando a `InterruptedException` |
| [NamedThread.java](NamedThread.java) | Nomeia a thread principal e uma segunda thread com `setName` e imprime os nomes, incluindo o nome padrão da thread sem nome |
| [ThreadPriority.java](ThreadPriority.java) | Define a prioridade máxima com `setPriority(Thread.MAX_PRIORITY)` e imprime a prioridade da thread |
| [ThreadYield.java](ThreadYield.java) | Thread contando de 0 a 9 chamando `Thread.yield` a cada passo para ceder a vez no escalonador |
| [VolatileThread.java](VolatileThread.java) | Variáveis `volatile` compartilhadas: a thread de apoio espera `ready` virar `true` para imprimir o valor de `number` definido pela principal |
