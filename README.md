# 🎞️ slides-aula — Skill do Claude Code para aulas em HTML animado

Skill para o [Claude Code](https://claude.com/claude-code) que cria **apresentações de aula em HTML/CSS/JS no estilo motion design**: uma ideia por slide, entradas animadas, passos revelados no clique, contadores, efeito de digitação, visão geral, laser e tela cheia — tudo pronto para projetar em sala.

Criada para as aulas do professor **Igor Cacerez** (Desenvolvimento de Sistemas), mas o motor e o template funcionam para qualquer apresentação.

> Você pede: *"cria os slides da aula sobre laços de repetição"*.
> O Claude monta o roteiro, escreve os slides, gera as imagens e (se você quiser) publica em um link.

---

## ✨ O que ela faz

| Etapa | O que acontece |
|---|---|
| 1. Entende a aula | Tema, turma, duração e objetivos (pergunta só se faltar algo essencial). |
| 2. Roteiro | Lista os slides: id, título curto, ideia única, efeito principal, imagem. |
| 3. Cria a pasta | `<slug>/index.html` a partir do template + pasta `img/`. |
| 4. Gera imagens | Usa **Codex CLI** ou **agy (Antigravity / Nano Banana)** com paleta coerente e sem texto na imagem. |
| 5. Revisa | Abre no navegador, passa por todos os slides e confere que nada estoura o palco 1600×900. |
| 6. Publica | Com seu OK, envia para o site via `scripts/publicar.mjs` e devolve o link. |

---

## 📁 Estrutura do repositório

```
slides-aula/
├── SKILL.md              # Instruções que o Claude segue (o "cérebro" da skill)
├── template/
│   └── index.html        # Deck modelo com todos os blocos e efeitos — ponto de partida
├── motor/
│   ├── deck.css          # Motor visual: palco 16:9, temas, blocos, animações
│   └── deck.js           # Motor de navegação: teclado, passador, swipe, passos, HUD…
└── scripts/
    └── publicar.mjs      # Publica/atualiza a pasta do deck no site (API de materiais)
```

A ideia central: **o mecanismo fica no motor, o slide só tem conteúdo**. Cada deck referencia
`/deck/deck.css` e `/deck/deck.js` hospedados no site — nunca copia o mecanismo para dentro dele.
Assim, melhorar o motor melhora todos os decks de uma vez.

---

## 🚀 Instalação

1. Clone dentro da pasta de skills do Claude Code:

   ```bash
   git clone https://github.com/igorcacerez/slides-aula ~/.claude/skills/slides-aula
   ```

   No Windows (PowerShell):

   ```powershell
   git clone https://github.com/igorcacerez/slides-aula "$env:USERPROFILE\.claude\skills\slides-aula"
   ```

2. Hospede o motor: copie `motor/deck.css` e `motor/deck.js` para o seu site em `/deck/`
   (ou ajuste os caminhos no template para onde você hospedar).

3. Pronto. No Claude Code, peça algo como:
   - "cria uma apresentação sobre banco de dados relacional"
   - "faz os slides da aula 05 de JavaScript"
   - "publica esse material em /materiais"

> **Adaptando para você:** o `SKILL.md` cita o site `igorcacerez.com.br` e pastas locais do Igor.
> Troque esses caminhos/URLs pelos seus antes de usar.

---

## 🧩 Como um slide é escrito

```html
<link rel="stylesheet" href="/deck/deck.css?v=2">

<body data-titulo="Aula 03 — Laços" data-tema="papel">

  <section class="slide" id="pergunta" data-nome="A pergunta">
    <div class="mega en">E se você tivesse que repetir isso 1000 vezes?</div>
  </section>

  <section class="slide" id="for" data-nome="O laço for">
    <div class="cab"><span class="cod">03</span><h2 class="tit">O laço <b>for</b></h2></div>
    <pre class="code en" style="--d:150"><span class="k">for</span> (let i = 0; i &lt; 3; i++) { … }</pre>
    <p class="texto" data-s="1">Inicia → testa → executa → incrementa.</p>
  </section>

<script src="/deck/deck.js?v=2"></script>
```

- **Palco fixo 1600×900**, escalado para qualquer tela; filhos do `.slide` são `position:absolute`.
- **Sempre tema claro** (`data-tema="papel"`) — é feito para projetor, onde slide escuro fica ilegível.
- **Versione o motor** (`?v=N`) por causa do cache de CDN; ao mudar o motor, suba o `N`.

### Blocos prontos
`.cab` (cabeçalho com risco animado) · `.mega` (título gigante) · `.destaque` · `.texto` ·
`.cx` / `.canto` (cartões técnicos) · `.escuro` · `.grade2/3/4` + `.card` · `.lista` ·
`.code` (realce `.k .s .c .f .n`) · `.term-cursor` · `.chip` · `.foto` (Ken Burns).

### Animações
- **Entrada:** `.en` `.enx` `.enr` `.zoom` `.pop` `.carimbo` `.cortina` `.sobe` `.glitch` — escalone com `style="--d:150"`.
- **Contínuas:** `.flutua` `.gira`; em SVG, `.desenha` desenha o traço.
- **Passos:** `data-s="1"`, `data-s="2"`… revelam a cada →. Variações `.de-baixo`, `.cresce`.
- **Atributos mágicos:**
  - `data-ic="codigo"` → ícone de traço (relogio, pessoas, banco, nuvem, ia, foguete, lampada, ok, x…)
  - `data-scr` → embaralha as letras ao entrar
  - `data-conta="149887" data-mil` → contador animado
  - `data-digita="texto" data-atraso="600"` → máquina de escrever

### API JavaScript
```js
Deck.on("for", { entra(slide) { /* … */ }, sai(slide) { /* … */ } })
Deck.ir(5); Deck.proximo(); Deck.anterior();
document.addEventListener("deck:passo", e => console.log(e.detail))
```

---

## ⌨️ Controles na apresentação

| Tecla | Ação |
|---|---|
| → / Espaço / PageDown (passador) | Próximo passo / slide |
| ← / PageUp | Voltar |
| **O** | Visão geral de todos os slides |
| **F** | Tela cheia |
| **L** | Laser |
| Swipe | Navegar no celular/tablet |

---

## 🖼️ Geração de imagens

Codex CLI:
```powershell
codex exec --skip-git-repo-check -C "<pasta-do-deck>" "Gere uma imagem 16:9 (1600x900) de <descrição>, estilo <estilo>, sem texto. Salve como img/capa.png."
```

agy (Nano Banana):
```powershell
agy -p "Use o Nano Banana para gerar uma imagem 16:9 de <descrição>, sem texto, e salve em img/capa.png" --add-dir "<pasta-do-deck>"
```

Se as duas falharem, a skill usa composição em CSS/SVG no lugar e avisa.

---

## 📤 Publicação

```powershell
$env:MATERIAIS_PASS = "<sua senha>"
node scripts/publicar.mjs ./aula-03-lacos --titulo "Aula 03 — Laços" --slug aula-03-lacos
```

Opções: `--descricao "..."`, `--oculto` (publica sem listar), `--site https://seusite.com`.
Credenciais só por variável de ambiente (`MATERIAIS_USER`, `MATERIAIS_PASS`) — **nunca grave a senha em arquivo**.
O script faz login, detecta se o slug já existe e cria ou atualiza o deck com todas as imagens.

> O script espera uma API com `POST /api/login` e `GET/POST/PUT /api/slides`. Se você não tiver esse
> backend, basta hospedar a pasta do deck como site estático.

---

## ✅ Checklist que a skill segue

- [ ] Começou do template; só o motor como mecanismo
- [ ] `<meta name="robots" content="noindex, nofollow">` e `<title>`
- [ ] Imagens com caminho relativo e todas existentes
- [ ] Nada estourando 1600×900; corpo ≥ 22px
- [ ] Navegado do primeiro ao último slide, com passos e visão geral
- [ ] Publicado só com OK e link entregue

---

Feito por **Igor Cacerez** com Claude Code.
