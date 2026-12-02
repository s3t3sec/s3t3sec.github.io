---
title: Redeemer
description: Enumeração de um servidor Redis acessível sem senha até a localização da chave flag.
platform: Hack The Box
os: Linux
difficulty: Very Easy
category: starting-point
tier: '0'
status: published
image: /images/machines/redeemer.png
imageAlt: 'Avatar da máquina Redeemer: chip vermelho com um relógio no centro, em uma moldura roxa.'
tags: [Hack The Box, Starting Point, Tier 0]
techniques: [Nmap, Redis, redis-cli, Enumeração de chaves, Acesso sem senha]
date: 2026-12-02
---

## Introdução

A Redeemer é uma máquina de dificuldade **Very Easy (Muito Fácil)** do Hack The Box, pertencente ao Starting Point — Tier 0.

Neste laboratório, vamos aprender a identificar e enumerar um banco de dados Redis, utilizando a ferramenta de linha de comando `redis-cli` para estabelecer uma conexão e consultar informações armazenadas no servidor.

## Reconhecimento e enumeração com Nmap

Como de costume, comecei varrendo o IP do alvo em busca de portas TCP abertas. Para isso, utilizei o Nmap:

```bash
nmap -p- --min-rate 5000 -T4 <IP_DO_ALVO>
```

**Explicação do comando:**

- `-p-`: realiza a varredura das 65.535 portas TCP.
- `--min-rate 5000`: solicita uma taxa mínima de envio de 5.000 pacotes por segundo para acelerar a varredura.
- `-T4`: utiliza um perfil de temporização mais agressivo.
- `<IP_DO_ALVO>`: representa o endereço da máquina do laboratório.

![Resultado da varredura Nmap mostrando a porta 6379/TCP aberta para Redis.](/images/writeups/redeemer/01-nmap-porta-6379.png)

*Varredura inicial que identificou a porta do Redis.*

O Nmap identificou apenas uma porta TCP aberta: **6379/TCP**, normalmente utilizada pelo Redis.

## Acesso ao banco de dados Redis

Tentei conectar à porta padrão do Redis sem fornecer uma senha. No shell Linux, executei:

```bash
redis-cli -h <IP_DO_ALVO> -p 6379
```

**Explicação do comando:**

- `redis-cli`: ferramenta de linha de comando utilizada para interagir com o Redis.
- `-h <IP_DO_ALVO>`: informa o endereço da máquina do laboratório.
- `-p 6379`: indica a porta padrão do Redis.

Após a conexão, os próximos comandos foram executados **no prompt interativo do Redis**, não no shell Linux. Digitei `ping` para testar se o servidor respondia. O comando Redis **PING** retornou **PONG**, confirmando a comunicação:

```text
ping
PONG
```

![Conexão pelo redis-cli e resposta PONG ao comando ping no prompt do Redis.](/images/writeups/redeemer/02-redis-cli-conexao-ping.png)

*Conexão ao Redis e teste de resposta com PING/PONG.*

## Enumeração e localização da flag

Para identificar os bancos de dados com chaves armazenadas, executei no prompt do Redis:

```text
info keyspace
```

![Saída de info keyspace mostrando db0 com quatro chaves.](/images/writeups/redeemer/03-redis-info-keyspace.png)

*Consulta às informações de chaves do Redis.*

A saída do comando **INFO keyspace** mostrou `db0`, o banco de índice `0`, com `keys=4`: quatro chaves armazenadas. Nenhum outro banco **com chaves** apareceu nessa saída; ela não indica quantos bancos vazios existem.

Em seguida, selecionei o banco de índice `0` e listei suas chaves:

```text
select 0
keys *
```

O comando `SELECT 0` escolheu `db0`, e `KEYS *` listou as quatro chaves do banco. Uma delas se chamava `flag`.

![Comandos select 0 e keys asterisco no Redis, com a chave flag entre as quatro chaves listadas.](/images/writeups/redeemer/04-redis-select-keys.png)

*Seleção de `db0` e listagem das chaves.*

## Flag

Para consultar a chave encontrada, utilizei o comando **GET flag** no prompt do Redis:

```text
get flag
```

![Comando get flag no Redis com o valor retornado totalmente coberto por uma tarja preta.](/images/writeups/redeemer/05-redis-get-flag-ocultada.png)

*Consulta à chave `flag`; seu valor foi ocultado na captura pública.*

## Medidas de mitigação

Algumas medidas que poderiam evitar esse problema são:

- **Restringir o acesso à rede:** permitir conexões à porta `6379/TCP` apenas de máquinas e aplicações autorizadas, utilizando regras de firewall e isolamento de rede.
- **Configurar autenticação:** utilizar mecanismos de autenticação e controle de permissões, como as Access Control Lists (ACLs) do Redis.
- **Evitar exposição pública:** não disponibilizar o serviço Redis diretamente na internet quando isso não for necessário.
- **Utilizar criptografia:** habilitar TLS quando aplicável, protegendo a comunicação entre clientes e servidor.

## Conclusão

Com a flag localizada, concluí a máquina **Redeemer**, do Hack The Box.

Durante o laboratório, aprendemos a identificar o serviço Redis por meio de uma varredura de portas com o Nmap, estabelecer uma conexão utilizando o `redis-cli` e enumerar bancos de dados e chaves para localizar informações armazenadas no servidor.

O principal aprendizado foi compreender como uma configuração inadequada de acesso pode permitir que usuários não autorizados consultem dados de um banco Redis.

Apesar de ser uma máquina introdutória, a Redeemer demonstra a importância de configurar corretamente os mecanismos de autenticação e restringir o acesso a serviços de rede.
