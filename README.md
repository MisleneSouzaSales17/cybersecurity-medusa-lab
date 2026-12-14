# Simulação de Ataques de Senha com Medusa em Ambiente Controlado

## Resumo

Este projeto documenta a utilização da ferramenta **Medusa** em um laboratório virtualizado composto por **Kali Linux**, **Metasploitable 2** e **DVWA (Damn Vulnerable Web Application)**.

O objetivo foi compreender o comportamento de mecanismos de autenticação diante de ataques de força bruta, password spraying e automação de credenciais, bem como avaliar controles defensivos capazes de reduzir a superfície de ataque.

> **Ambiente restrito para fins acadêmicos.**
>
> Todos os testes foram executados em máquinas virtuais isoladas, pertencentes ao próprio laboratório. Nenhum sistema de terceiros foi utilizado.

---

## Objetivos

- Avaliar a eficácia de credenciais fracas em serviços expostos.
- Compreender técnicas de autenticação automatizada.
- Analisar o comportamento do Medusa em diferentes protocolos.
- Documentar evidências e limitações observadas.
- Identificar medidas de mitigação aplicáveis em ambientes corporativos.

---

## Ambiente de Laboratório

| Componente | Descrição |
|------------|------------|
| Sistema de Ataque | Kali Linux |
| Sistema Alvo | Metasploitable 2 |
| Aplicação Web | DVWA |
| Ferramenta Principal | Medusa |
| Plataforma de Virtualização | Oracle VirtualBox |
| Topologia | Rede Interna / Host-Only |

---

## Estrutura do Projeto

```text
.
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
├── evidencias/
│   ├── ftp/
│   ├── smb/
│   └── dvwa/
└── screenshots/
```

---

## Wordlists Utilizadas

As listas abaixo foram criadas exclusivamente para validação dos cenários do laboratório.

### Usuários

```text
user
msfadmin
admin
root
```

### Senhas

```text
123456
password
qwerty
msfadmin
```

---

## Metodologia

A execução dos testes seguiu as seguintes etapas:

1. Identificação do serviço alvo.
2. Validação da conectividade entre as máquinas virtuais.
3. Preparação das wordlists.
4. Execução dos cenários utilizando Medusa.
5. Registro das evidências obtidas.
6. Análise dos resultados.
7. Definição de recomendações de mitigação.

---

## Cenário 1 – Avaliação de Autenticação FTP

### Objetivo

Verificar a existência de credenciais fracas ou padrão em serviços FTP expostos.

### Resultado

- Autenticação bem-sucedida com credenciais de baixa complexidade.
- Ausência de bloqueio após múltiplas tentativas.
- Inexistência de mecanismos de proteção contra força bruta.

### Evidências

Adicionar capturas de tela dos testes realizados.

---

## Cenário 2 – Avaliação de Login Web (DVWA)

### Objetivo

Analisar a resistência do mecanismo de autenticação da aplicação web.

### Resultado

- Diferenças significativas entre os níveis de segurança da aplicação.
- Necessidade de tratamento de sessões e tokens.
- Aumento da complexidade para automação nos níveis mais elevados.

### Evidências

Adicionar capturas de tela e logs relevantes.

---

## Cenário 3 – Autenticação SMB

### Objetivo

Avaliar a exposição de contas suscetíveis a senhas previsíveis.

### Resultado

- Contas vulneráveis puderam ser identificadas em ambiente de teste.
- O protocolo respondeu adequadamente às tentativas controladas.
- O cenário demonstrou os riscos associados ao uso de senhas reutilizadas.

### Evidências

Adicionar capturas de tela e registros de autenticação.

---

## Limitações

- Dependência da qualidade das wordlists.
- Sensibilidade à latência da rede.
- Necessidade de gerenciamento de sessões em aplicações web.
- Variações de comportamento entre protocolos e serviços.

---

## Recomendações de Segurança

- Implementar autenticação multifator (MFA).
- Adotar políticas robustas de senha.
- Eliminar credenciais padrão.
- Configurar rate limiting.
- Aplicar bloqueio temporário após falhas consecutivas.
- Monitorar eventos de autenticação.
- Realizar revisões periódicas de contas e privilégios.

---

## Lições Aprendidas

Os testes demonstraram que mecanismos de autenticação mal configurados podem ser comprometidos mesmo com listas reduzidas de credenciais. A adoção de controles básicos de segurança reduz significativamente a efetividade de tentativas automatizadas e contribui para uma postura defensiva mais madura.

---

## Tecnologias Utilizadas

- Kali Linux
- Medusa
- Metasploitable 2
- DVWA
- VirtualBox
- Linux CLI
- TCP/IP

---
