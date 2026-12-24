
# POC_Modules_Distribution, Sistema de Módulos Java (JPMS)

## Propósito

Estudo do Java Platform Module System (JPMS), introduzido no Java 9. Demonstra como definir módulos, declarar dependências (`requires`), expor pacotes (`exports`) e usar o mecanismo de `ServiceLoader`.

## Módulos

| Módulo | Papel |
|---|---|
| [application](application) | Módulo consumidor principal. Carrega o serviço com `ServiceLoader` e chama `authenticate()` sem conhecer a implementação |
| [security](security) | Módulo de interface e contrato de segurança. Exporta a interface `SecurityManager` |
| [securityImpl](securityImpl) | Módulo de implementação. Declara `provides SecurityManager with SecurityManagerImpl` e lê as credenciais de um JSON com Gson |

## Como funciona

O projeto é dividido em três módulos interdependentes:

- **[security](security)**, define a interface de contrato (API pública)
- **[securityImpl](securityImpl)**, implementa o contrato via `ServiceLoader`
- **[application](application)**, consome o serviço sem depender da implementação diretamente

## Como estudar

1. Leia os arquivos `module-info.java` de cada módulo.
2. Trace o fluxo: `application` → `security` (interface) ← `securityImpl` (impl).
3. Observe como `ServiceLoader` desacopla interface de implementação.

> Este módulo não segue o padrão `examples/exercises`, o próprio código multi-módulo é o exemplo.
