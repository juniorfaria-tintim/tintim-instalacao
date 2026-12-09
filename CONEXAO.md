# Como ligar o Tintim ao seu assistente

O roteiro só funciona com o Tintim ligado ao assistente. Se ainda não estiver, o próprio assistente mostra o caminho da
ferramenta que você usa (passo 0 do [instalacao.md](instalacao.md)). Este arquivo junta os caminhos num lugar só.

**Conferido em 09/12/2026** na página do Tintim [Assistente de IA](https://s.tintim.app/assistente-de-ia/) (pede login
no Tintim; a página tem uma aba para cada ferramenta) e, no Claude Code, na ajuda do próprio comando (versão 2.1.333).
Os menus das ferramentas mudam com o tempo; se algo daqui não bater com a tela, vale a página do Tintim.

**Em qualquer ferramenta:** o endereço do Tintim é `https://s.tintim.app/mcp`, a autenticação é OAuth e não existe
Client ID nem Client Secret. A autorização acontece na tela **Autorizar acesso** do Tintim, no navegador. Se o
navegador abrir na tela de login do Tintim, entre no Tintim nesse navegador e peça a conexão de novo.

## Claude no navegador (claude.ai) ou no aplicativo Claude Desktop

Qualquer plano serve. No gratuito cabe só 1 conector personalizado.

1. Abra este link, que já traz o nome e o endereço do Tintim preenchidos:
   https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tintim&connectorUrl=https%3A%2F%2Fs.tintim.app%2Fmcp
   O aviso de que o conector veio de um link externo é esperado.
2. Clique em **Continuar** e depois em **Adicionar** (não mexa na parte avançada).
3. Clique em **Vincular** e, na tela do Tintim, em **Autorizar**.
4. Numa conversa, o Tintim aparece no **+** ao lado da caixa de mensagem, em **Conectores**, já ligado.

O mesmo botão fica no Tintim: menu **Assistente de IA**, aba **Claude Desktop e claude.ai**, botão **Adicionar o
Tintim ao Claude**. Em plano Team ou Enterprise, só o dono da organização adiciona conectores; essa aba traz uma
mensagem pronta para mandar a ele.

## Claude Code

O link do Claude no navegador não é o caminho aqui. O Claude Code exige plano pago do Claude.

1. Abra o Terminal do computador, fora de uma conversa com o Claude, e rode:
   ```bash
   claude mcp add --scope user --transport http tintim https://s.tintim.app/mcp
   ```
   O `--scope user` faz o Tintim valer em todas as pastas. Sem ele, a conexão fica presa à pasta onde o comando rodou.
2. Ainda no terminal, peça a autorização:
   ```bash
   claude mcp login tintim
   ```
   O navegador abre a tela do Tintim: clique em **Autorizar** e volte ao terminal. Em versão antiga, que não tem esse
   comando: abra o `claude`, digite `/mcp`, escolha `tintim` e **Authenticate**.
3. Confira com `claude mcp list`: o `tintim` aparece como conectado.
4. Abra uma conversa **nova** do Claude Code e cole a frase de novo. A conversa que já estava aberta não enxerga o
   Tintim.

Se travar:
- O `/mcp` diz que não há servidor: o Tintim ficou preso a outra pasta. Rode `claude mcp remove tintim` e repita o
  passo 1.
- O login não conclui: ele precisa de um terminal aberto e expira em cerca de 2 minutos. Rode de novo.

## ChatGPT

Qualquer plano serve. Faça no computador, em chatgpt.com: o aplicativo de celular não adiciona.

1. Na barra lateral, **Plugins** > **Adicionar** > **Adicionar servidor MCP personalizado**.
2. Nome: **Tintim**. Em Conexão, **URL do servidor**: `https://s.tintim.app/mcp`. Autenticação: **OAuth**, sem mexer
   nas configurações avançadas. Marque **Entendo e quero continuar** e clique em **Criar como plugin**.
3. Clique em **Continuar em Tintim** e, na tela do Tintim, em **Autorizar**.
4. Numa conversa, digite **@** e escolha **Tintim**. A escolha vale só para aquela mensagem: escolha de novo em cada
   mensagem em que o assistente precisar do Tintim.

Conta de empresa (Business, Enterprise ou Edu): talvez só um administrador consiga adicionar. A aba **ChatGPT** da
página do Tintim traz uma mensagem pronta para mandar a ele. Antes de algumas alterações, o ChatGPT pergunta se pode
usar o Tintim: clique em **Permitir uma vez**.

## Cursor

Precisa do Cursor atualizado e de plano pago do Cursor.

1. Na página do Tintim, aba **Cursor**, clique em **Adicionar o Tintim ao Cursor** e deixe o navegador abrir o Cursor.
2. Confirme a instalação do servidor `tintim`.
3. Em **Customize** > **MCPs**, na linha do `tintim`, clique em **Authenticate** (ou **Connect**) e, na tela do
   Tintim, em **Autorizar**.

Sem o botão, crie o arquivo `~/.cursor/mcp.json` com o endereço do Tintim (o modelo está na aba Cursor), feche e
abra o Cursor e siga do passo 3. Se o `tintim` aparecer conectado com 0 ferramentas, remova, feche o Cursor por
completo e conecte de novo.

## VS Code

Precisa do VS Code atualizado e do Copilot ativo (o plano gratuito do Copilot basta).

1. Na página do Tintim, aba **VS Code**, clique em **Adicionar o Tintim ao VS Code** e deixe o navegador abrir o VS
   Code.
2. Clique em **Install** e, se ele perguntar, em **Trust**. Depois em **Allow** para a autenticação.
3. Na tela do Tintim, clique em **Autorizar**.
4. No chat do Copilot, escolha **Local**, abra **Configure Tools** e marque `tintim`.

Sem o botão: paleta de comandos > **MCP: Add Server...** > **HTTP**, cole `https://s.tintim.app/mcp`, dê o nome
`tintim` e salve como **Global**. No Copilot de empresa (Business ou Enterprise), quem administra o GitHub precisa
ligar a política de servidores MCP.

## Outra ferramenta

Nas configurações da ferramenta, procure onde ela adiciona um conector personalizado ou um servidor MCP remoto e cole
`https://s.tintim.app/mcp`. Se ela perguntar como autenticar, escolha OAuth e deixe Client ID e Client Secret em
branco. Se ela pedir um arquivo de configuração, o modelo está na aba **Outro cliente** da página do Tintim.

Se a ferramenta só aceitar a conexão com um segredo de cliente preenchido, ela não conclui: fale com o suporte do
Tintim antes de gastar tempo.

## Conectou, mas o assistente não usa o Tintim

- Abra uma conversa nova e cole a frase de novo: muitos assistentes só carregam o Tintim numa conversa nova.
- No Claude, confira no **+** > **Conectores** que a chave do Tintim está ligada.
- No ChatGPT, escolha o Tintim com **@** na mensagem.
- Se o assistente disser que perdeu o acesso, conecte de novo. Tudo o que você conectou fica no Tintim, em
  **Aplicativos conectados**, com um botão para desconectar.

Suporte do Tintim: https://tintim.app/chamar-o-suporte-no-whatsapp/
