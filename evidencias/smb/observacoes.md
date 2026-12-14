# Observações

## Objetivo

Avaliar a exposição de credenciais fracas em serviços SMB.

## Resultados

- Foi possível realizar a autenticação utilizando credenciais previsíveis.
- O serviço respondeu às tentativas automatizadas.
- Não foram observados mecanismos de MFA.
- A utilização de senhas simples aumentou a exposição do serviço.

## Impacto

Contas com senhas fracas podem permitir acesso indevido a compartilhamentos de rede e recursos internos.

## Recomendações

- Implementar MFA quando possível.
- Utilizar senhas complexas.
- Monitorar eventos de autenticação SMB.
- Bloquear contas após múltiplas falhas consecutivas.