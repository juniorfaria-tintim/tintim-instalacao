# Instalação do Tintim com o seu assistente de IA

Um roteiro que o seu assistente de IA (Claude, ChatGPT e outros) lê e segue para instalar e configurar o Tintim com
você, conversando. Primeiro ele mostra, com os dados da sua conta, o que você disse que precisa ver; depois deixa o
rastreio configurado.

**Para quem:** dono de negócio, gestor de tráfego ou agência que acabou de contratar o Tintim e quer sair da conversa
com a conta pronta.

## Antes de começar

Conecte o WhatsApp da empresa no Tintim, lendo o QR code com o celular. É a única parte que o assistente não faz por
você. Se o Tintim ainda não estiver ligado ao seu assistente, ele mesmo mostra o caminho certo para a ferramenta que
você usa.

## A frase para colar

Abra uma conversa nova no seu assistente e cole:

> Quero instalar o Tintim. Leia as instruções em https://raw.githubusercontent.com/juniorfaria-tintim/tintim-instalacao/main/instalacao.md e siga do começo ao fim, uma pergunta de cada vez.

Se o assistente não conseguir abrir o endereço, abra o arquivo [instalacao.md](instalacao.md), copie o texto inteiro e
cole na conversa.

O assistente pede a sua confirmação antes de gravar qualquer coisa e nunca pede senha, token ou chave no chat.

## Os arquivos

| Arquivo | Para que serve |
| --- | --- |
| [instalacao.md](instalacao.md) | O roteiro que o assistente lê. É a fonte da verdade: se outro arquivo discordar dele, vale ele. |
| [PROMPT.md](PROMPT.md) | Só a frase para colar. |
| [FLUXO.md](FLUXO.md) | O roteiro em linguagem simples, passo a passo: o que o assistente pergunta, o que faz sozinho e o que você aprova. |
| [CONEXAO.md](CONEXAO.md) | Como ligar o Tintim em cada ferramenta (Claude, Claude Code, ChatGPT, Cursor, VS Code e outras). |

## Como mudar o roteiro

Mudar o comportamento do assistente é mudar o texto do `instalacao.md`. Depois de mudar, confira se o `FLUXO.md` e o
`CONEXAO.md` continuam batendo com ele. O endereço do `instalacao.md` não muda: é ele que os clientes recebem.
