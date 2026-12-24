# POC_Annotations / exercises

Exercícios de anotações customizadas, do módulo [POC_Annotations](../README.md).

| Exercício | O que faz |
|---|---|
| [CustomAnnotationSecurityConfig](CustomAnnotationSecurityConfig) | Cria `@SecurityConfig`, só para classes, com atributo `allowed` formado por anotações `@Group` com o perfil de acesso |
| [CustomAnnotationWithReflection](CustomAnnotationWithReflection) | Cria `@Transaction` para construtores e métodos, visível em runtime via Reflection, com atributo `rollback` padrão `false` |
