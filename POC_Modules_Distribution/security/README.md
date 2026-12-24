
# security

Módulo de interface e contrato de segurança do [POC_Modules_Distribution](../README.md). É a API pública que [application](../application) consome e que [securityImpl](../securityImpl) implementa.

## Arquivos

| Arquivo | O que faz |
|---|---|
| [src/module-info.java](src/module-info.java) | Declara o módulo `security` e exporta o pacote `br.com.myapplication.security` |
| [src/br/com/myapplication/security/SecurityManager.java](src/br/com/myapplication/security/SecurityManager.java) | Interface do contrato, com o método `authenticate(username, password)` retornando `boolean` |
