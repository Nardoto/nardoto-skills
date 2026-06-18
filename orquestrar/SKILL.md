---
name: orquestrar
description: Orquestra varias IAs (Claude, Codex, Gemini, Antigravity) em paralelo dentro do Nardoto Studio pra executar tarefas grandes que se decompoem em sub-tarefas independentes. Use quando o usuario pedir multiplas geracoes simultaneas (ex: 5 imagens em paralelo), pipelines com revisao (gera/revisa/corrige), ou trabalho que se divide entre IAs diferentes (claude escreve, codex revisa, agy ilustra). Abre N abas internas do TerminalPanel sem poluir o ambiente com janelas externas.
---

# Skill: Orquestrar Multi-IA

Voce tem acesso a uma infra de orquestracao que abre ate 30 abas de terminal **dentro** do Nardoto Studio (sem janelas externas), cada uma rodando uma IA em modo interativo com tool calling FULL (incluindo geracao de imagem nativa em Codex/Antigravity).

## Quando usar esta skill

- Tarefa se decompoe em sub-tarefas independentes (ex: "gere 10 imagens 16:9 do personagem X em poses diferentes")
- Pipeline encadeado com varias IAs (ex: "Claude escreve roteiro, Codex revisa, Antigravity gera ilustracoes")
- Trabalho longo que rodaria em serie mas pode rodar em paralelo

Quando NAO usar: tarefa pequena, sequencial natural, ou que cabe em uma unica conversa.

## Fluxo obrigatorio

### 1. Entenda a missao
Releia o pedido do usuario. Se algo critico esta ambiguo (formato de saida, quantidade exata, prompts especificos por item), pergunte UMA pergunta direta antes de avancar. Nao pergunte detalhes secundarios.

### 2. Trace o plano
Decida internamente (sem mostrar todo o raciocinio):
- **Lanes**: quais sub-tarefas independentes? Quantas?
- **Provider de cada lane**: claude (escrita longa/raciocinio), codex (codigo + imagens com referencia), agy/antigravity (imagens 16:9 nativas, ja tem skill propria pra isso), gemini (raciocinio + tools), shell (script puro sem IA).
- **Sinal de fim de cada lane**: `sentinel` (a IA escreve `###STEP_DONE###` ao terminar) ou `files` (a IA gera um arquivo num caminho conhecido; o watcher detecta quando o tamanho fica estavel).
- **Maestro**: NAO crie maestro se as lanes sao independentes. Crie maestro (uma lane Claude que pilota as outras) **somente** quando a coordenacao precisa decidir branches em runtime.

### 3. Crie arquivos auxiliares se o plano pedir
Antes de disparar a orquestracao, escreva qualquer script Python, JSON de input, ou prompt customizado que as lanes vao consumir. Use a tool `Write`.

### 4. Crie OS DOIS arquivos no workspace do usuario

Salve em `<workspaceDir>/orchestrations/<nome-curto>.orch.json`:

```json
{
  "name": "<nome legivel da tarefa>",
  "workspaceDir": "<cwd absoluto do projeto>",
  "lanes": [
    {
      "id": "imagem-1",
      "provider": "agy",
      "args": ["--dangerously-skip-permissions"],
      "initialPrompt": "Gere uma imagem 16:9 do personagem X em pose de oracao, fundo do deserto. Salve em outputs/imagem-1.png. Termine respondendo apenas ###STEP_DONE###",
      "waitFor": {
        "files": [{ "path": "outputs/imagem-1.png", "minSizeBytes": 50000, "stableForMs": 1500 }],
        "timeoutMs": 600000
      }
    }
  ],
  "concurrency": { "maxParallel": 10, "staggerMs": 800 }
}
```

A extensao `.orch.json` e a chave: o FileTree do Nardoto Studio detecta essa extensao e, ao **duplo clique**, dispara `orchestrate:start` via IPC interno. As abas aparecem dentro do TerminalPanel do Studio, **sem janelas externas**. Duplo clique no mesmo arquivo FORA do Studio (no Explorer do Windows) abre como JSON num editor de texto — comportamento inofensivo, nao executa nada.

Tambem disponivel via Bash (se voce mesma quer rodar agora, sem esperar o usuario clicar):

```bash
nardoto-orchestrate init --file <workspaceDir>/orchestrations/<nome-curto>.orch.json
```

### 5. Mande o caminho pro usuario

Apos criar o arquivo, responda ao usuario com algo do tipo:

> Pronto. Pra rodar, abra o Nardoto Studio e du-clique em `orchestrations/<nome-curto>.orch.json` no FileTree esquerdo. As N abas vao aparecer no TerminalPanel do Studio (Studio precisa estar aberto). Pra acompanhar ao vivo, abra o TerminalPanel.

### 6. Acompanhe e relate

Se voce mesma disparou (passo 4 alternativo via Bash) e capturou `runId` + `runRoot`:

```bash
cat <runRoot>/summary.json                # snapshot do run
cat <runRoot>/lanes/<id>/output.log       # output de uma lane
```

Faca polling moderado (a cada 10-30s). Quando todas lanes estiverem em `done` (ou alguma `failed`), relate o resultado pro usuario com os caminhos dos artefatos gerados.

## Schema de uma lane

```json
{
  "id": "string-unica-no-run",
  "provider": "claude | codex | agy | gemini | shell",
  "args": ["--dangerously-skip-permissions"],
  "initialPrompt": "Texto enviado no stdin do CLI assim que ele inicializa.",
  "cwd": "caminho-opcional relativo ao workspaceDir",
  "waitFor": {
    "sentinel": "###STEP_DONE###",
    "files": [{ "path": "outputs/x.png", "minSizeBytes": 50000, "stableForMs": 1500 }],
    "timeoutMs": 600000
  }
}
```

`waitFor` aceita `sentinel` OU `files` (ou os dois — primeiro que disparar). Sempre defina `timeoutMs` (lanes esquecidas ficariam "running" eternamente).

## Maestro (so quando precisa)

Se a coordenacao for dinamica (decisoes em runtime), crie uma lane chamada `maestro` com provider `claude`. No `initialPrompt` dela, cole o conteudo de [maestro-base.md](../../../src/data/orchestrationTemplates/maestro-base.md) + a missao especifica. O maestro vai ter `NARDOTO_RUN_ID`/`NARDOTO_RUN_ROOT` no env dele e pode chamar `nardoto-orchestrate spawn/write/wait/kill` pra controlar as outras lanes a partir de DENTRO do PTY dele.

## Regras de prompt das lanes

- **Sempre** instrua a lane a escrever os arquivos esperados em caminhos relativos ao workspace (NUNCA absolutos hardcoded).
- **Sempre** termine o initialPrompt com instrucao pra escrever `###STEP_DONE###` ao final, mesmo se voce esta usando `files` como criterio (defesa em profundidade).
- Para gerar imagens com referencia de personagem: copie a imagem de referencia pra `outputs/refs/` antes de spawnar a lane e instrua a lane a ler de la.
- Para lanes que dependem de saida de outra: NAO encadeie no mesmo run. Faca um run que gera os outputs, espere terminar, faca outro run que usa esses outputs como input. Mais simples que coordenar deps dentro do mesmo run.

## Stagger e rate limit

O runner ja espaca spawns em 800ms (evita race no PTY). NAO mude `staggerMs` salvo motivo forte. Se alguma lane cair em menos de 10s, o runner assume rate-limit e tenta 2 vezes mais com 30s de delay. Sem acao necessaria sua.

## Exemplo concreto: 5 imagens em paralelo

```bash
cat > /tmp/cfg.json <<'EOF'
{
  "name": "5-imagens-personagem-x",
  "workspaceDir": "C:/Users/tharc/Videos/canal-final/projetos/elias",
  "lanes": [
    { "id": "i1", "provider": "agy", "args": ["--dangerously-skip-permissions"], "initialPrompt": "Gere imagem 16:9 do profeta Elias em oracao, deserto, salve em outputs/elias-1.png. Termine com ###STEP_DONE###", "waitFor": { "files": [{ "path": "outputs/elias-1.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } },
    { "id": "i2", "provider": "agy", "args": ["--dangerously-skip-permissions"], "initialPrompt": "Gere imagem 16:9 do profeta Elias correndo de Jezabel, salve em outputs/elias-2.png. Termine com ###STEP_DONE###", "waitFor": { "files": [{ "path": "outputs/elias-2.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } },
    { "id": "i3", "provider": "agy", "args": ["--dangerously-skip-permissions"], "initialPrompt": "Gere imagem 16:9 do profeta Elias na caverna do Horebe, salve em outputs/elias-3.png. Termine com ###STEP_DONE###", "waitFor": { "files": [{ "path": "outputs/elias-3.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } },
    { "id": "i4", "provider": "agy", "args": ["--dangerously-skip-permissions"], "initialPrompt": "Gere imagem 16:9 do profeta Elias confrontando os profetas de Baal, salve em outputs/elias-4.png. Termine com ###STEP_DONE###", "waitFor": { "files": [{ "path": "outputs/elias-4.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } },
    { "id": "i5", "provider": "agy", "args": ["--dangerously-skip-permissions"], "initialPrompt": "Gere imagem 16:9 do profeta Elias sendo arrebatado ao ceu em carruagem de fogo, salve em outputs/elias-5.png. Termine com ###STEP_DONE###", "waitFor": { "files": [{ "path": "outputs/elias-5.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } }
  ],
  "concurrency": { "maxParallel": 5, "staggerMs": 800 }
}
EOF
nardoto-orchestrate init --file /tmp/cfg.json
```

5 abas do TerminalPanel abrem, cada uma com Antigravity gerando uma imagem. O usuario ve tudo dentro do Studio, sem janelas externas.
