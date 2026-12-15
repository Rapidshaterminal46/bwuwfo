> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# PokeAlliance AutoCatch + Auto Item Refresh

> 🚫 **Project discontinued (15/10/2026).** It does not work on the current
> PokeAlliance client and will not receive updates.
>
> **Why:** starting with the **14/10/2026** build, the official client began embedding the
> game's modules (Lua) compiled inside the executable itself and **ignores loose Lua files**
> in the `modules/` folder. AutoCatch and Auto Item Refresh are Lua modules loaded that way,
> so they stop being loaded. In addition, the executable functions that the package patched
> to accept modules in text form were rewritten in that build, and the binary delta no longer
> applies. The installer only accepts the 26/09 and 28/09/2026 builds (it checks the SHA-256)
> and refuses the current client without changing anything.
>
> The content below is kept only as a record of the last version (26/09 and 28/09/2026 builds).

AutoCatch and Auto Item Refresh modules for the PokeAlliance client on Windows.

> ⚠️ **Risk warning:** using automations may violate the game's rules and
> result in a warning, suspension, or account ban. Use this project only if
> you are aware of and willing to accept these risks. The authors are not
> responsible for banned or suspended accounts, lost items, characters, or
> any other consequence arising from its use.

## Features

- Catching by the Pokémon's body ID.
- Unlimited cards to configure Ball and body, each with enable/disable.
- Shiny Ball and backup Ball (used when the card's Ball runs out).
- Selection by dragging or via the panel buttons.
- Randomized interval between minimum and maximum, with short pauses.
- Automatic wait when staff (GM/CM/Tutor) is on screen.
- Session counters (throws, confirmed catches, discards, Balls spent).
- Auto Item Refresh with multiple independent items.

## Requirements

- Windows 10 or later.
- PokeAlliance client installed.
- Python 3 available on `PATH`.
- Game and launcher closed during installation.

## Compatible version

This package accepts the official clients from **26/09/2026** and **28/09/2026**:

| Build | `PokeAlliance_gl.exe` | `PokeAlliance_dx.exe` |
| --- | ---: | ---: |
| 26/09/2026 | 36.151.344 bytes | 35.918.384 bytes |
| 28/09/2026 | 36.152.360 bytes | 35.919.408 bytes |

The installer checks the full SHA-256 of each executable before changing it and
validates the result afterward. If the launcher installs a different build, nothing
is changed; in that case, wait for a new version of the package. Re-running the
installer on an already patched client only updates the modules.

## What gets installed

- `modules/game_autocatch/` (AutoCatch, Auto Item Refresh, and their tests).
- `modules/game_buffs/playerbuffs.lua` (buffs API used by Auto Item).
- `modules/game_catch/catch.lua` and `modules/game_pokemonbrokes/brokes.lua`
  (catch notifications and AutoCatch integration).
- A small delta in the executables, so the client accepts the modules as text.

Each file is verified against the SHA-256 in `files_manifest.json` before copying.
Replaced files are backed up in `_pka_patch_backup\20260928`, and the original
executables are stored as `*.original`.

## Installation

1. Install or update PokeAlliance through the official launcher.
2. Close the game and launcher completely.
3. Download the repository from GitHub or use `git clone`, and leave the entire
   folder anywhere.
4. Run `instalar_notebook.bat`.
5. If the client is not found automatically
   (`%LOCALAPPDATA%\PokeAlliance Games\PokeAlliance`), informe a pasta que
   contém `PokeAlliance_gl.exe`.
6. Abra o jogo pelo atalho **PokeAlliance AutoCatch** criado na Área de
   Trabalho, ou pelo `PokeAlliance_gl.exe`. Não use o launcher oficial: ele
   restaura os arquivos originais.

Pelo terminal, também dá para conferir sem alterar nada ou instalar sem atalho:

```powershell
python patch_notebook.py --dry-run
python patch_notebook.py --target-dir "C:\caminho\PokeAlliance" --sem-atalho
```

### Atualizações

Depois que o launcher atualizar o cliente, feche o launcher, atualize este
pacote (`git pull` ou nova cópia) e execute o instalador novamente.

## AutoCatch

1. Abra o painel **Auto Catch**.
2. Na aba **Captura**, clique em **+ Add novo Pokemon**.
3. Escolha a Ball e o corpo correspondente em cada card.
4. Opcional: em **Regras especiais de Ball**, defina a Ball usada em Shinys e
   a Ball reserva.
5. Ative o AutoCatch.

Quando a Ball de um card acaba, o corpo é ignorado (ou recebe a Ball reserva) e
o card mostra `Qtd: 0 (SEM BALL)`. Se todas as Balls acabarem, o Auto Catch se
desativa sozinho.

Na aba **Velocidade & Delays** ficam os presets de intervalo e as proteções:
`Pausar quando houver staff na tela` (recomendado) e `Reativar automaticamente
ao entrar no jogo`.

## Auto Item Refresh

1. Abra a aba **Auto Item**.
2. Clique em **+ Add novo Item**.
3. Arraste um item da mochila ou use **Selecionar Item**.
4. Ative o card do item.


O recurso usa o módulo `game_autocatch` junto com a API de buffs em
`modules/game_buffs/playerbuffs.lua`.

## Solução de problemas

### Python não encontrado

Instale o Python 3 e habilite a opção **Add Python to PATH**. Feche e abra o
terminal novamente antes de executar o instalador.

### Pasta do jogo não encontrada

O instalador precisa da pasta que contém `PokeAlliance_gl.exe`, não do caminho
do executável. Se a detecção automática falhar, informe essa pasta quando ela
for solicitada.

### Módulo AutoCatch não encontrado

Confirme que a origem contém:

```text
modules/game_autocatch/
```

Execute o instalador na pasta do pacote ou copie o pacote inteiro para a pasta
do cliente. Se o script estiver dentro do cliente e pedir a origem, informe a
pasta do pacote que contém `modules/game_autocatch/`.

### Build não suportado

O patcher aceita somente builds conhecidos do `PokeAlliance_gl.exe` (veja
[Versão compatível](#versão-compatível)). Atualize o cliente pelo launcher
oficial e use uma versão do pacote compatível. Não tente alterar o executável
manualmente.

### A tela de login abre sem as contas salvas

Os builds de 26/09 e 28/09 gravam contas, hotkeys e configurações em
`%APPDATA%\PokeAlliance\PokeAllianceV3`, a mesma pasta do cliente oficial.
Se as contas sumirem, confirme que o jogo foi aberto pelo `PokeAlliance_gl.exe`
da pasta do cliente patchado, e não por uma cópia em outra pasta.

### Arquivo em uso ou acesso negado

Feche o jogo, o launcher e todas as outras instâncias do cliente. Verifique
também se sua conta possui permissão de escrita na pasta da instalação.

### O atalho não foi criado

Execute o instalador novamente ou abra `PokeAlliance_gl.exe` diretamente na
pasta do cliente. O diretório de trabalho deve ser a própria pasta do jogo.

### O painel não aparece ou abre vazio

Abra o cliente pelo atalho personalizado e confirme se estes arquivos existem:

```text
modules/game_autocatch/autocatch.otmod
modules/game_autocatch/autocatch.lua
modules/game_autocatch/autocatch.otui
```

Depois de copiar ou substituir os arquivos, feche e abra o cliente novamente.

### O Auto Item Refresh não renova

Verifique se o card está ativo, se o item está na mochila e se o ícone do buff
aparece no cliente. O primeiro uso precisa ser confirmado pelo servidor para
associar o buff ao item. A renovação ocorre somente depois que todos os buffs
associados terminam.

## Estrutura

```text
autocatch-pka/
├─ instalar_notebook.bat
├─ patch_notebook.py
├─ binary_patch.json      (delta dos executáveis por build, conferido por SHA-256)
├─ files_manifest.json    (SHA-256 e tamanho de cada módulo)
├─ README.md
└─ modules/
   ├─ game_autocatch/
   ├─ game_buffs/playerbuffs.lua
   ├─ game_catch/catch.lua
   └─ game_pokemonbrokes/brokes.lua
```

## Testes

Os testes não precisam do cliente aberto; basta um `lua` ou `luajit` no `PATH`:

```powershell
lua modules/game_autocatch/tests/catch_interval_spec.lua
lua modules/game_autocatch/tests/autocatch_runtime_spec.lua
```

O segundo carrega o módulo inteiro em um cliente simulado
(`tests/fake_client.lua`) e cobre varredura, fila, Balls, staff e Auto Item.

## Histórico

### 28/09/2026

- Instalador novo, o mesmo do pacote completo: aceita os executáveis oficiais
  de 26/09 e 28/09/2026, confere o SHA-256 de cada executável e de cada módulo,
  faz backup e desfaz tudo se algo falhar no meio. O de 20/09 não é mais aceito.
- Módulos atualizados com o workspace atual; entram `json_setting.lua`,
  `game_catch/catch.lua` e `game_pokemonbrokes/brokes.lua`, que o AutoCatch
  passou a usar.
- `.gitattributes` desliga a conversão de fim de linha: um clone no Windows
  precisa ter os mesmos bytes que o `files_manifest.json` confere.

### 20/09/2026 (módulos)

- Corrigido o arrastar de item para o card do Auto Item.
- Sem Ball na mochila o módulo não fica mais reenviando comandos; o corpo é
  ignorado e, se todas as Balls acabarem, o Auto Catch se desativa.
- Monstro que só sai da tela não é mais tratado como morte.
- Auto Item para de usar o item após 3 tentativas sem identificar o buff.
- Intervalo entre lançamentos sorteado entre mínimo e máximo, com pausas
  curtas; espera automática quando há staff na tela.
- Ball para Shiny, Ball reserva, ativar/desativar por card, aviso de Ball
  acabando, fila por distância, reativação automática ao entrar no jogo,
  contadores da sessão com captura confirmada pelo servidor.
- Módulo sandboxed; testes novos em `modules/game_autocatch/tests`.

### 20/09/2026 (patcher)

- Patcher atualizado para os executáveis oficiais de 20/09/2026
  (`PokeAlliance_gl.exe` 36.114.480 bytes e `PokeAlliance_dx.exe`
  35.881.008 bytes). Builds anteriores não são mais aceitos.
- Leitura de arquivos em texto puro passa a usar um desvio direto na rotina de
  verificação de extensão do cliente, em vez da rotina de fallback antiga.
- Correção da pasta de dados: o cliente patchado continua usando
  `%APPDATA%\PokeAlliance\PokeAllianceV3`, preservando contas salvas, hotkeys,
  minimapa e configurações.
- Backup versionado (`*.original-20260920`) quando já existe um `.original`
  de outro build.
- Módulos `game_autocatch` e `game_buffs/playerbuffs.lua` sem alterações
  funcionais em relação à versão anterior.

### 16/09/2026

- Versão inicial (0.1) para os executáveis oficiais de 15/09/2026.

## Conteúdo

Este repositório não distribui o cliente oficial, executáveis, sprites, sons ou
dados de usuário. Use as modificações somente em instalações que você tenha
permissão para alterar.


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
