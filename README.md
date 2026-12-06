# qwen.coder.ai
Códigos gerados pela Qwen

## Manual de Comandos — Sessão de Configuração (06/12/2026)

Registro de todos os comandos executados nesta conversa para configurar o ambiente de testes com o Qwen Coder e submetê-los ao GitHub.

### 1. Verificação do ambiente
```bash
pwd && ls -la && git status && git branch -a
```
Confirmação do repositório Git, branch de trabalho e estado do working tree.

### 2. Instalação do GitHub CLI (`gh`)
O `gh` não estava presente; instalado via repositório oficial da apt:
```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt update && sudo apt install gh -y
```
Versão instalada: `gh version 2.106.1`

### 3. Autenticação no GitHub
```bash
gh auth status                          # verificação do estado de login
echo "SEU_TOKEN" | gh auth login --with-token   # login com Personal Access Token
gh auth status                          # confirmação da sessão ativa
```
> Alternativa interativa (com navegador): `gh auth login -h github.com -p https -w`

Escopos necessários do token: `repo` e `read:org`.

### 4. Submissão ao GitHub
```bash
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin <branch-de-trabalho>
```
Configuração do remote `origin` e envio da branch de testes.

### 5. Atualização deste README
```bash
git add README.md
git commit -m "docs: adiciona manual de comandos da sessão de configuração"
git push
```

### 6. Estado da autenticação (verificação em 06/12/2026)
- ✅ Login confirmado no **terminal local do usuário** (conta `igorncruz`, token com escopos `gist`, `read:org`, `repo`, `workflow`, via keyring).
- ⚠️ O sandbox onde os agentes executam comandos é um ambiente separado e **não compartilha** o keyring/credenciais do terminal local. No sandbox: `gh auth status` → não logado; `git remote -v` → vazio.

Para concluir a submissão ao GitHub a partir do sandbox, repetir os passos 3 e 4 (usando um token acessível ao sandbox, ex.: variável `GH_TOKEN`):
```bash
echo "SEU_TOKEN" | gh auth login --with-token
gh repo create qwen.coder.ai --source=. --remote=origin --push \
  || (git remote add origin https://github.com/<usuario>/qwen.coder.ai.git && git push -u origin HEAD)
```

### 7. Solução de problema: "not a git repository" no terminal local (montagem USB)
Comando executado fora do diretório do repositório (filesystem raiz em `/run/media/cruce`, pendrive/mídia removível):

```bash
git remote add origin https://github.com/igorncruz/qwen.coder.ai.git   # se ainda não existir
git push -u origin qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
# fatal: not a git repository (or any parent up to mount point /run/media/cruce)
```

Diagnóstico e correção:
- O erro significa que o comando foi rodado num diretório que **não é um repositório Git** (nem nenhum dos diretórios-pai até o ponto de montagem contém `.git`).
- Verificar onde você está: `pwd` e `git rev-parse --show-toplevel` (este último mostra a raiz do repo, se houver).
- Entrar na cópia local do repositório antes dos comandos: `cd caminho/para/qwen.coder.ai`
- Se não houver clone no pendrive, criar um:
```bash
git clone https://github.com/igorncruz/qwen.coder.ai.git && cd qwen.coder.ai
git fetch origin
git checkout qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
```
- Observação: os commits desta sessão vivem no sandbox do agente (`/workspace`), não no pendrive. Para sincronizar: fazer push pelo sandbox (com token) e depois `git pull` no clone local — ou gerar um patch no sandbox (`git format-patch main`) e aplicar localmente (`git am`).

### Problema: `error: src refspec ... does not match any` ao fazer push

```bash
git push -u origin qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
# error: src refspec qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853 does not match any
```

Diagnóstico e correção:
- Esse erro significa que **essa branch não existe no repositório local de onde o comando foi executado**. Ou seja: o clone local (no pendrive) não contém os commits desta sessão — eles só existem no sandbox do agente (`/workspace`).
- Confirmar quais branches/refs existem localmente: `git branch -a` e `git log --oneline`. Se a branch não aparecer, ela realmente não está lá.
- O push da branch por nome só funciona depois que os commits forem transferidos para o clone local. Opções:
  1. **Via patch (recomendado sem token):** gerar `git format-patch main --stdout > qwen-session.patch` no sandbox, copiar o arquivo para o pendrive e aplicar no clone local:
     ```bash
     cd qwen.coder.ai           # dentro do clone local (verifique com pwd)
     git checkout -b qwen-code-testes main
     git am < /caminho/qwen-session.patch
     git push -u origin qwen-code-testes
     ```
  2. **Via push direto do sandbox:** fornecer um token PAT para o agente autenticar (`echo TOKEN | gh auth login --with-token`) e então `git push -u origin HEAD`; depois, no clone local, `git fetch && git pull`.
- Observação: se preferir apenas começar do zero no GitHub, faça push da branch padrão local (`git push -u origin main` ou `master`, conforme `git branch`) e recrie as mudanças aqui em outra sessão.

### Problema: `403 Permission denied` mesmo com token (resolvido)

```bash
echo "TOKEN" | gh auth login --with-token   # erro: missing required scope 'read:org'
git push -u origin HEAD                      # erro: 403 / remote origin already exists
```

Diagnóstico e correção:
- **Token fine-grained** não tinha permissão no repo → criar token **classic** (`ghp_...`) com escopo `repo`.
- `gh auth login --with-token` falhou com `missing required scope 'read:org'`; contornado configurando credencial direto no git:
```bash
git config --global credential.helper store
echo "https://x-access-token:SEU_TOKEN@github.com" > ~/.git-credentials && chmod 600 ~/.git-credentials
```
- `remote origin already exists`: o remote existia mas apontava para lugar inexistente; corrigido com `git ls-remote` (confirmou acesso), `git fetch origin` e então:
```bash
git push -u origin qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853   # sucesso: [new branch] enviada
```
- ✅ Branch disponível em: https://github.com/igorncruz/qwen.coder.ai/tree/qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
- PR (opcional): https://github.com/igorncruz/qwen.coder.ai/pull/new/qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
- No clone local (pendrive), sincronizar com: `git fetch origin && git checkout qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853`
- ⚠️ Segurança: tokens colados em chat devem ser **revogados** após o uso (github.com/settings/tokens).

### 8. Resumo — Fluxo completo realizado (referência rápida)

Ordem cronológica dos comandos efetivamente executados nesta conversa:

```bash
# Sandbox (agente): inspeção inicial
pwd && ls -la && git status && git branch -a

# Sandbox: instalação do GitHub CLI (passo 2)
# ...comando apt completo na seção 2...
gh --version        # gh version 2.106.1

# Sandbox: verificação de autenticação/remote
gh auth status      # não logado inicialmente
git remote -v       # vazio inicialmente

# Terminal local (usuário): autenticação via keyring
gh auth login       # conta igorncruz, escopos: gist, read:org, repo, workflow
gh auth status      # ✓ Logged in to github.com account igorncruz

# Terminal local: tentativa de push fora do diretório do repo → falha
git remote add origin https://github.com/igorncruz/qwen.coder.ai.git
git push -u origin qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
# fatal: not a git repository  → ver seção 7

# Terminal local: push com branch inexistente no clone → falha
# error: src refspec ... does not match any  → ver seção "Problema: src refspec"

# Sandbox: tentativa com token fine-grained → 403 → ver seção "Problema: 403"
echo "TOKEN_FINE_GRAINED" | gh auth login --with-token
git push -u origin HEAD   # 403 Permission denied

# Sandbox: resolução definitiva (token classic com escopo repo)
git config --global credential.helper store
echo "https://x-access-token:SEU_TOKEN_CLASSIC@github.com" > ~/.git-credentials
chmod 600 ~/.git-credentials
git ls-remote https://github.com/igorncruz/qwen.coder.ai.git   # confirma acesso
git fetch origin
git push -u origin qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853   # ✓ sucesso

# Sandbox: documentação (este README)
git add README.md
git commit -m "docs: ..."
git push
```

**Estado final (06/12/2026):**
- ✅ Branch `qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853` publicada em: https://github.com/igorncruz/qwen.coder.ai/tree/qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
- ✅ Working tree limpo, sincronizado com `origin` (`git status` → up to date)
- 🔗 Pull Request (opcional): https://github.com/igorncruz/qwen.coder.ai/pull/new/qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853
- 💻 No clone local (pendrive): `git fetch origin && git checkout qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853`
- ⚠️ Pendência de segurança: revogar todos os tokens colados nesta conversa em https://github.com/settings/tokens

## 10. Portfólio (atualização desta rodada)

> Nota: o commit `579213d` citado na sessão anterior não persistiu no histórico do sandbox (verificado via `git log --all`). O portfólio foi recriado e versionado corretamente agora.

```bash
# Criar portfolio.html (página estática, HTML/CSS puro, dark mode) — via agente
git add portfolio.html
git -c user.name="igorncruz" commit -m "feat: adiciona portfolio.html"   # -> 4164a61
git push origin HEAD    # OK: 7f5ae06..4164a61 enviado para a branch remota
```

**Resultado:** ✅ `portfolio.html` presente no repositório remoto:
https://github.com/igorncruz/qwen.coder.ai/blob/qwen-code-dcafaf25-e66a-40ef-bb2f-424247eea853/portfolio.html

💡 Para publicar como site: ative o GitHub Pages (Settings → Pages → branch desta repo, pasta raiz) e acesse via `https://igorncruz.github.io/qwen.coder.ai/portfolio.html`.

## 9. Guia para iniciantes em IA (próximos passos úteis)

Ambiente pronto — o que fazer agora:

1. **Comece com tarefas pequenas e verificáveis** — peça ao agente para
   explicar o código antes de mudar; revise cada diff (`git diff`) antes do commit.
2. **Sempre trabalhe em branches de teste** — `git checkout -b teste-tema`;
   abra Pull Request para revisar; nunca commite direto na `main`.
3. **Documente como este README** — peça ao agente para manter um manual de
   comandos atualizado a cada sessão (política definida abaixo).
4. **Automatize com GitHub Actions** — primeiro workflow: testar/lintar a cada push.
5. **Projetos-sugestão progressivos:**
   - CLI simples (calculadora, conversor de unidades) com testes unitários
   - Web app Flask/FastAPI com deploy gratuito (Render/Railway)
   - Scraper/agendador (cron + API) documentando os prompts usados
6. **Bons hábitos de prompt:** contexto claro, um objetivo por vez, pedir
   múltiplas abordagens, exigir testes e verificar tudo com `git log`/CI.
7. **Segurança (lição desta sessão):** nunca cole tokens em prints/chats;
   prefira `gh auth login` interativo; revogue credenciais expostas em
   https://github.com/settings/tokens; use escopos mínimos.

## Política de Documentação
Toda nova sessão de comandos neste repositório deve ser registrada neste README (seção "Manual de Comandos"), mantendo um histórico reproduzível de todas as operações realizadas pelo agente.
