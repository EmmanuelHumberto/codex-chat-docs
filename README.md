# Codex Chat CLI Setup

Este repositório local descreve como configurar e usar o `codex_chat.py` como chat interativo no terminal, tanto em Debian 13 quanto em Windows 10. O histórico da conversa fica salvo em `~/.codex_chat_history.json`, criando uma base local de consultas.

## O que o script faz

- Usa somente a biblioteca padrão (`urllib.request`) para enviar `POST` ao endpoint `https://api.openai.com/v1/chat/completions` com o modelo `gpt-4o-mini`.
- Salva cada mensagem em `~/.codex_chat_history.json` e lê o histórico toda vez que você inicia o chat.
- Destaca visualmente as respostas do Codex, blocos e trechos de código, além de exibir sua pergunta colorida quando o terminal suporta ANSI.
- Tem comandos úteis: `/help`, `/reset`, `/exit`.

## Passo a passo para Debian 13

1. Garanta que o Python 3 e o Git estão instalados:
   ```bash
   sudo apt update && sudo apt install -y python3 python3-venv git
   ```
2. Copie o `codex_chat.py` para um diretório de projeto (exemplo: `~/Projetos`). Se ele estiver num repositório existente, você pode apenas mantê-lo lá.
3. Crie um ambiente virtual:
   ```bash
   cd ~/Projetos
   python3 -m venv venv
   source venv/bin/activate
   ```
4. Opcional: não há dependências extras; o script usa apenas a biblioteca padrão.
5. Configure sua chave OpenAI (substitua `sk-...` pela sua):
   ```bash
   export OPENAI_API_KEY="sk-..."
   ```
6. Crie um alias permanente (`~/.bashrc` ou `~/.zshrc`):
   ```bash
   echo "alias codex-chat='python3 ~/Projetos/codex_chat.py'" >> ~/.bashrc
   source ~/.bashrc
   ```
7. Agora basta rodar `codex-chat`, digitar perguntas e aproveitar o histórico colorido.
8. Para destacar códigos e comentários, mantenha `CODEX_CHAT_COLOR` em `1` (padrão); você pode desativar com `export CODEX_CHAT_COLOR=0` se quiser texto simples.

## Passo a passo para Windows 10

1. Instale o Python 3.13 (use o instalador oficial https://www.python.org/downloads/windows/). Marque _Add Python to PATH_.
2. Clone este repositório (ou copie `codex_chat.py`) para um diretório, por exemplo `C:\Users\SeuUsuario\Projetos`.
3. Abra o PowerShell e crie um ambiente virtual:
   ```powershell
   cd C:\Users\SeuUsuario\Projetos
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
4. Defina a chave da OpenAI (ajuste para o seu valor):
   ```powershell
   $env:OPENAI_API_KEY = 'sk-...'
   ```
5. Crie um alias no PowerShell (adicione ao seu `Microsoft.PowerShell_profile.ps1`):
   ```powershell
   Set-Alias codex-chat python C:\Users\SeuUsuario\Projetos\codex_chat.py
   ```
   Ou use:
   ```powershell
   function codex-chat { python C:\Users\SeuUsuario\Projetos\codex_chat.py }
   ```
6. Execute `codex-chat` no PowerShell; você verá o prompt `Você:` e poderá conversar com o Codex localmente.

## Logs e histórico

- O arquivo `~/.codex_chat_history.json` (ou `%USERPROFILE%\.codex_chat_history.json` no Windows) guarda todas as mensagens, permitindo indexar/consultar depois.
- Use `/reset` para limpar o histórico e `/help` para ver comandos.

## Publicando no GitHub

1. Crie um repositório vazio no GitHub (por exemplo, `codex-chat-docs`).
2. Adicione a origem remota e envie:
   ```bash
   cd ~/Projetos/codex-chat-docs
   git add README.md
   git commit -m "Add installation guide"
   git remote add origin https://github.com/SEU_USUARIO/codex-chat-docs.git
   git push -u origin main
   ```
3. Se estiver usando SSH:
   ```bash
   git remote add origin git@github.com:SEU_USUARIO/codex-chat-docs.git
   git push -u origin main
   ```

⚠️ Este ambiente não tem acesso ao seu GitHub privado, então execute os passos 2/3 acima no seu terminal com credenciais válidas para publicar.
