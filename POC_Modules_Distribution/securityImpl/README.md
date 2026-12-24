
# securityImpl

Módulo de implementação do [POC_Modules_Distribution](../README.md). Implementa o contrato do módulo [security](../security) e se registra como provedor do serviço, para ser descoberto pelo `ServiceLoader` sem o [application](../application) depender dele diretamente.

## Arquivos

| Arquivo | O que faz |
|---|---|
| [src/module-info.java](src/module-info.java) | Declara o módulo `securityImpl`: `requires security`, `com.google.gson` e `java.logging`, `provides SecurityManager with SecurityManagerImpl` e `opens` do pacote de modelo para reflexão do Gson |
| [src/br/com/myapplication/security/impl/SecurityManagerImpl.java](src/br/com/myapplication/security/impl/SecurityManagerImpl.java) | Implementação de `authenticate()`: loga a tentativa com `java.util.logging`, lê as credenciais do JSON com Gson e compara a senha |
| [src/br/com/myapplication/security/impl/model/Credential.java](src/br/com/myapplication/security/impl/model/Credential.java) | Record com `username` e `password` |
| [src/br/com/myapplication/security/impl/model/Credentials.java](src/br/com/myapplication/security/impl/model/Credentials.java) | Guarda a lista de credenciais e busca a senha pelo nome de usuário com stream |
| [resources/credentials.json](resources/credentials.json) | Arquivo JSON com as credenciais lidas pela implementação |
| [resources/logging.properties](resources/logging.properties) | Configuração do `java.util.logging` usada pela implementação, com handler de console |
