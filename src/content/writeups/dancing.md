---
title: Dancing
description: Enumeração de compartilhamentos SMB e acesso ao WorkShares sem fornecer uma senha.
platform: Hack The Box
os: Windows
difficulty: Very Easy
category: starting-point
tier: '0'
status: published
image: /images/machines/dancing.png
imageAlt: 'Avatar da máquina Dancing: duas pessoas dançando diante de telas verdes, em uma moldura roxa.'
tags: [Hack The Box, Starting Point, Tier 0]
techniques: [Nmap, SMB, Enumeração de compartilhamentos, Acesso sem senha]
date: 2026-11-30
---

## Introdução

A Dancing é uma máquina de dificuldade **Very Easy (Muito Fácil)** do Hack The Box, pertencente ao Starting Point — Tier 0.

Nesta máquina, vamos aprender sobre o protocolo Server Message Block (SMB), utilizado principalmente para compartilhar arquivos, diretórios e impressoras em uma rede. Vamos enumerar os compartilhamentos e observar como permissões de acesso inadequadas podem expor informações armazenadas no servidor.

## Reconhecimento e enumeração com Nmap

Como de costume, comecei varrendo o IP do alvo em busca de portas TCP abertas:

```bash
nmap -p- --min-rate 5000 -T4 <IP_DO_ALVO>
```

**Explicação do comando:**

- `-p-`: verifica as 65.535 portas TCP.
- `--min-rate 5000`: solicita uma taxa mínima de envio de 5.000 pacotes por segundo para acelerar a varredura.
- `-T4`: utiliza um perfil de temporização mais agressivo.
- `<IP_DO_ALVO>`: representa o endereço da máquina do laboratório.

![Resultado da varredura Nmap com as portas TCP abertas, incluindo 445/TCP.](/images/writeups/dancing/01-varredura-portas-nmap.png)

*Varredura inicial das portas TCP.*

O Nmap identificou diversas portas abertas, incluindo a `445/TCP`. Como ainda não havia feito a detecção de versões, não era possível determinar com precisão todos os serviços em execução.

Para investigar a porta `445/TCP`, continuei com o Nmap:

```bash
nmap -sC -sV -p 445 <IP_DO_ALVO>
```

**Explicação do comando:**

- `-sC`: executa os scripts padrão do Nmap Scripting Engine (NSE).
- `-sV`: tenta identificar o serviço e sua versão.
- `-p 445`: direciona a análise à porta `445/TCP`.

![Enumeração Nmap da porta 445 mostrando SMB 3.1.1 e a configuração de SMB Signing.](/images/writeups/dancing/02-enumeracao-smb-nmap.png)

*Enumeração do serviço SMB na porta 445.*

O resultado mostrou o protocolo SMB e a mensagem `Message signing enabled but not required`: o **SMB Signing** estava habilitado, mas não era obrigatório. A assinatura ajuda a verificar a integridade e a autenticidade das mensagens SMB. Quando ela não é exigida, conexões podem ocorrer sem essa proteção. Essa configuração é distinta das permissões de acesso aos compartilhamentos que examinei a seguir. O Nmap também mostrou a data e a hora do servidor.

## Acesso ao servidor via SMB

Concentrei a investigação na porta `445/TCP`. Primeiro, usei o `smbclient` para listar os compartilhamentos oferecidos pelo servidor, sem fornecer uma senha:

```bash
smbclient -L //<IP_DO_ALVO>/ -N
```

**Explicação do comando:**

- `smbclient`: cliente usado para interagir com recursos SMB.
- `-L`: lista os compartilhamentos disponíveis no servidor.
- `//<IP_DO_ALVO>/`: indica o servidor que está sendo consultado.
- `-N`: impede a solicitação de senha, permitindo testar o acesso sem fornecê-la.

![Saída do smbclient listando os compartilhamentos SMB, entre eles WorkShares.](/images/writeups/dancing/03-compartilhamentos-smb.png)

*Compartilhamentos encontrados no servidor.*

A listagem apresentou `ADMIN$`, `C$`, `IPC$` e `WorkShares`. O `WorkShares` chamou minha atenção por ser um compartilhamento usado para trocar informações de trabalho. Após a listagem, o `smbclient` exibiu uma falha ao tentar consultar o grupo de trabalho via SMB1; isso não impediu que os compartilhamentos fossem listados.

Para acessar o `WorkShares`, executei:

```bash
smbclient //<IP_DO_ALVO>/WorkShares -N
```

![Conexão ao compartilhamento WorkShares pelo smbclient, com o prompt interativo SMB.](/images/writeups/dancing/04-acesso-workshares.png)

*Conexão ao compartilhamento WorkShares sem fornecer uma senha.*

O prompt `smb: \>` mostrou que a conexão ao compartilhamento foi estabelecida sem que eu fornecesse usuário ou senha.

## Navegação no compartilhamento e localização da flag

### Diretórios de Amy.J e James.P

Dentro do terminal interativo do `smbclient`, usei `ls` para listar o conteúdo do compartilhamento:

```text
ls
```

![Listagem do WorkShares mostrando os diretórios Amy.J e James.P.](/images/writeups/dancing/05-diretorios-workshares.png)

*Diretórios encontrados no WorkShares.*

Os diretórios `Amy.J` e `James.P` chamaram minha atenção. Comecei pelo diretório de Amy, usando `cd` e depois `ls`:

```text
cd Amy.J
ls
```

![Listagem do diretório Amy.J mostrando o arquivo worknotes.txt.](/images/writeups/dancing/06-diretorio-amy.png)

*Arquivo `worknotes.txt` no diretório de Amy.*

Para visualizar o arquivo, utilizei o comando `more` no `smbclient`:

```text
more <nome_do_arquivo>
```

![Conteúdo do arquivo worknotes.txt exibido no terminal.](/images/writeups/dancing/07-notas-amy.png)

*Leitura das anotações de trabalho de Amy.*

O resultado não trouxe a flag. Em seguida, examinei o diretório `James.P` com os mesmos comandos de navegação e listagem:

```text
cd James.P
ls
```

![Listagem do diretório James.P mostrando o arquivo flag.txt.](/images/writeups/dancing/08-diretorio-james.png)

*Arquivo `flag.txt` no diretório de James.*

### Leitura da flag

Para ler o arquivo encontrado, utilizei:

```text
more flag.txt
```

![Tela de leitura do arquivo flag.txt com o valor da flag ocultado.](/images/writeups/dancing/09-flag-oculta.png)

*Leitura de `flag.txt`; o valor da flag foi ocultado na captura pública.*

## Conclusão

Durante a resolução da Dancing, identifiquei um serviço SMB exposto e enumerei seus compartilhamentos. Devido a uma configuração inadequada de controle de acesso, foi possível acessar o `WorkShares` sem fornecer uma senha, navegar pelos diretórios e visualizar os arquivos armazenados.

Em um ambiente corporativo real, essa configuração poderia expor documentos internos, informações confidenciais e até credenciais de funcionários. A máquina demonstra a importância de configurar corretamente as permissões de acesso aos recursos compartilhados em uma rede.

## Medidas de mitigação

- Desabilitar o acesso anônimo e de convidados quando desnecessário.
- Aplicar o princípio do menor privilégio.
- Configurar corretamente as permissões de compartilhamento e NTFS.
- Tornar o SMB Signing obrigatório.
- Restringir o acesso à porta `445/TCP` por meio de regras de firewall.
- Monitorar e auditar o acesso aos compartilhamentos.
