# Codex Chat CLI

Guia para instalar, configurar e usar o `codex_chat.py` como chat interativo no terminal. O script mantém o histórico em `~/.codex_chat_history.json` (ou `%USERPROFILE%\.codex_chat_history.json` no Windows) e aplica realces coloridos para facilitar a leitura de respostas, código e comentários.

## O que o script atual faz

- Envia `POST` para `https://api.openai.com/v1/chat/completions` usando `gpt-4o-mini` (ou outro modelo definido via `CODEX_CHAT_MODEL`).
- Persiste todo o histórico em `~/.codex_chat_history.json` e carrega as conversas em cada inicialização.
- Aplica cores diferentes para suas mensagens verdes, respostas amarelas, blocos de código em ciano, trechos inline em magenta e comentários em cinza escuro.
- Comandos `/help`, `/reset` (limpa o histórico) e `/exit` estão disponíveis durante o chat.
- Cores podem ser desligadas definindo `CODEX_CHAT_COLOR=0` (Linux/macOS) ou `$env:CODEX_CHAT_COLOR=0` no PowerShell.

## Instalação no Debian 13

1. Instale Python 3 e Git:
   ```bash
   sudo apt update && sudo apt install -y python3 python3-venv git
   ```
2. Garanta que o arquivo `codex_chat.py` está em um diretório de trabalho (por exemplo `~/Projetos`).
3. Crie e ative um ambiente virtual:
   ```bash
   cd ~/Projetos
   python3 -m venv venv
   source venv/bin/activate
   ```
4. Não há dependências extras; o script usa apenas a biblioteca padrão.
5. Configure sua chave OpenAI:
   ```bash
   export OPENAI_API_KEY="sk-..."
   ```
6. Crie um alias permanente no shell:
   ```bash
   echo "alias codex-chat='python3 ~/Projetos/codex_chat.py'" >> ~/.bashrc
   source ~/.bashrc
   ```
7. Execute `codex-chat`, faça perguntas e veja as respostas coloridas sendo salvas no histórico local.
8. Para consultar o histórico manualmente use `cat ~/.codex_chat_history.json` ou importe esse JSON em uma ferramenta de busca.

## Instalação no Windows 10

1. Instale Python 3.13 do site oficial (marque _Add Python to PATH_ durante a instalação).
2. Copie `codex_chat.py` para um diretório como `C:\Users\SeuUsuario\Projetos`.
3. Crie e ative um ambiente virtual no PowerShell:
   ```powershell
   cd C:\Users\SeuUsuario\Projetos
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
4. Defina sua chave OpenAI:
   ```powershell
   $env:OPENAI_API_KEY = 'sk-...'
   ```
5. Defina um alias ou função no seu perfil (`Microsoft.PowerShell_profile.ps1`):
   ```powershell
   function codex-chat { python C:\Users\SeuUsuario\Projetos\codex_chat.py }
   ```
6. Rode `codex-chat` e interaja com o prompt `Você:`. O histórico fica em `%USERPROFILE%\.codex_chat_history.json`.

## Logs e histórico detalhado

- `~/.codex_chat_history.json` (ou `%USERPROFILE%\.codex_chat_history.json`) registra cada troca como `role`, `content` e pode ser usado para buscas ou anexado a outra ferramenta.
- A pasta `~/Projetos/codex-chat-docs` pode conter scripts auxiliares (como `codex_http.py`/`codex_menu.sh`) para automatizar chamadas ou abrir o Swagger local.
- Adicione `/reset` durante o chat para começar de novo e `/help` para ver comandos a qualquer momento.

## Publicando no GitHub

1. Crie um repositório remoto no GitHub, por exemplo `codex-chat-docs`.
2. No diretório local execute:
   ```bash
   git add README.md
   git commit -m "Atualiza guia do Codex chat"
   git remote add origin https://github.com/SEU_USUARIO/codex-chat-docs.git
   git push -u origin main
   ```
3. Para SSH em vez de HTTPS:
   ```bash
   git remote set-url origin git@github.com:SEU_USUARIO/codex-chat-docs.git
   git push -u origin main
   ```

> ⚠️ Substitua `SEU_USUARIO` pela sua conta GitHub. Não é possível enviar as alterações automaticamente daqui; execute os comandos acima no seu terminal com acesso à rede.
