---
name: slides-aula
description: Cria apresentações de aula do professor Igor Cacerez em HTML/CSS/JS no estilo motion (animadas, uma ideia por slide), usando o motor padrão /deck/deck.js + /deck/deck.css do site igorcacerez.com.br, gera as imagens com Codex CLI ou agy (Nano Banana) e publica em igorcacerez.com.br/slide/<slug>. Use quando o Igor pedir "cria um slide/apresentação/aula sobre X", "faz os slides da aula", "monta uma apresentação pros alunos", ou pedir para publicar/atualizar um material em /materiais.
---

# Slides de aula — motor padrão do Igor

Cada apresentação é **uma pasta** com `index.html` + `img/`. Todo o mecanismo (escala 16:9, navegação por teclado/passador/swipe, passos, corte animado entre slides, visão geral, laser, tela cheia, HUD com progresso, ícones, contadores, efeito de digitar/embaralhar) já vem do motor hospedado no site. **Nunca copie esse mecanismo para dentro do slide** — só escreva conteúdo e o CSS de layout daquele deck.

```html
<link rel="stylesheet" href="/deck/deck.css">
…
<script src="/deck/deck.js"></script>
```

O site fica atrás da Cloudflare (cache de até 4h): **sempre referencie o motor com versão** (`/deck/deck.css?v=N`, `/deck/deck.js?v=N`) e, quando mudar o motor, suba o `N` no template e nos decks que devem pegar a mudança. Versão atual: `v=2`.

Fontes do motor: `C:\Users\Igor\Desktop\projetos\portfolio-igor\public\deck\` (deck.js / deck.css). Modelo completo: `template/index.html` desta skill — **sempre comece copiando ele**.

## Fluxo

1. **Entender a aula**: tema, turma (ex.: Desenvolvimento de Sistemas – SENAI), duração, objetivos. Se faltar algo essencial, pergunte uma vez; senão assuma o padrão (turma técnica de DS, ~12–20 slides).
2. **Roteiro**: liste os slides (id, título curto, ideia única, efeito principal, imagem?). Uma ideia por slide; texto curto e grande — é projetado em sala.
3. **Criar a pasta** em `C:\Users\Igor\Desktop\slides\<slug>\` com `index.html` (a partir do template) e `img/`.
4. **Gerar imagens** (seção abaixo) e salvar em `img/` com nomes descritivos (`capa.png`, `banco-de-dados.png`).
5. **Revisar no navegador**: sirva a pasta com o motor disponível — ex.: rode o site local (`pnpm build && pnpm start` com `PORT=8787 DATA_DIR=./data` no portfolio-igor) e publique como oculto, ou troque temporariamente `/deck/` por `https://igorcacerez.com.br/deck/` só para pré-visualizar. Passe por todos os slides (→, O para visão geral), confira que nada estoura o palco 1600×900 e que os passos fazem sentido.
6. **Publicar** (só com o OK do Igor): `node scripts/publicar.mjs <pasta> --titulo "Aula 03 — Laços" --slug aula-03-lacos` com `MATERIAIS_PASS` no ambiente (peça a senha ao Igor se não estiver definida; nunca grave a senha em arquivo). Ou ele arrasta a pasta em `igorcacerez.com.br/materiais`. O link final é `https://igorcacerez.com.br/slide/<slug>`.

## Regras do motor

- **SEMPRE tema claro**: `<body data-titulo="Texto do HUD" data-tema="papel">`. O Igor apresenta em projetor e slide escuro fica ilegível — nunca use `noite` a menos que ele peça explicitamente. Imagens em tela cheia levam overlay claro (gradiente off-white `rgba(240,240,236,.95)` → transparente) com texto escuro por cima; cartões e chips com fundo branco; acentos com bom contraste em fundo claro (ex.: âmbar escuro `#C26A00`, vermelho `#D7141D`, teal `#0A8A94`). Texto branco só sobre a própria imagem com gradiente escuro local (ex.: legenda em card de foto).
- Palco fixo **1600×900**. Dentro de `.slide`, filhos diretos são `position:absolute` — posicione com `left/top/width` em px. Margem lateral padrão 96px; conteúdo começa em `top: 300px` quando há `.cab`.
- `<section class="slide" id="ideia" data-nome="Nome que aparece no corte">`. `data-sem-hud` esconde o HUD (capa/encerramento). `.liso` remove a grade de fundo.
- Cores via variáveis: `--papel --papel2 --branco --tinta --tinta2 --cinza --linha --acento --acento2 --ok --frio`. Fontes: `--tit` (Anton, títulos em caixa alta), `--txt` (Inter), `--mono` (JetBrains Mono). Para mudar a identidade de um deck, sobrescreva as variáveis no `:root`/`body` do próprio slide.

### Blocos prontos
`.cab > .cod + .tit` (cabeçalho com risco animado) · `.mega` (título gigante) · `.destaque` · `.texto` · `.cx` / `.canto` (cartões com cantos técnicos) · `.escuro` · `.grade2/.grade3/.grade4` + `.card` (com `.icw`, `h3`, `p`) · `.lista` · `.code` (com `.k .s .c .f .n` para realce) · `.term-cursor` · `.chip` · `.foto > img + .tag` (Ken Burns).

### Animação (motion)
- Entradas ao entrar no slide: `.en` (sobe), `.enx` (da esquerda), `.enr` (da direita), `.zoom`, `.pop`, `.carimbo`, `.cortina`, `.sobe`, `.glitch`. Escalone com `style="--d:150"` (ms).
- Contínuas: `.flutua`, `.gira`; SVG com `.desenha` (traço sendo desenhado).
- **Passos** (revelar ao apertar →): `data-s="1"`, `data-s="2"`… Variações: `.de-baixo`, `.cresce`.
- Atributos: `data-ic="codigo"` (ícone de traço: relogio, pessoas, prazo, celular, quadro, conversa, pasta, codigo, terminal, banco, nuvem, ia, raio, alvo, foguete, livro, lampada, selo, dinheiro, olho, caneta, repete, seta, ok, x; `data-corta` risca), `data-scr` (embaralha letras), `data-conta="149887" data-mil` (contador; `<small>` vira sufixo), `data-digita="texto" data-atraso="600"` (máquina de escrever).
- Ganchos JS por slide: `Deck.on("id", { entra(slide){}, sai(slide){} })`. API: `Deck.ir(n)`, `Deck.proximo()`, `Deck.anterior()`, eventos `deck:entra` e `deck:passo`.
- Princípios: movimento com propósito (guia o olho para a ideia), 2–4 elementos animados por slide, easing `var(--ease)`, atrasos de 100–200ms entre itens, nada piscando sem motivo. Varie os layouts entre slides (impacto, lista com foto, código, números, comparação ✓/✗, citação, linha do tempo) para manter a turma atenta. Use slides "impacto" (pergunta gigante) a cada 4–6 slides.

## Imagens (Codex CLI ou agy / Nano Banana)

Gere só imagens que acrescentam (capa, cenas, metáforas visuais). Estilo coerente dentro do deck: descreva no prompt a paleta do tema (ex.: "fundo off-white #F0F0EC, detalhes em vermelho #D7141D e preto", ou "fundo preto, acentos verde-limão #d7ff45"), proporção e "sem texto na imagem".

Codex (tem geração de imagem nativa):
```powershell
codex exec --skip-git-repo-check -C "C:\Users\Igor\Desktop\slides\<slug>" "Gere uma imagem 16:9 (1600x900) de <descrição>, estilo <estilo>, sem texto. Salve como img/capa.png. Responda só com o caminho salvo."
```

agy (Antigravity, Nano Banana):
```powershell
agy -p "Use o Nano Banana para gerar uma imagem 16:9 de <descrição>, estilo <estilo>, sem texto, e salve em img/capa.png" --add-dir "C:\Users\Igor\Desktop\slides\<slug>" --dangerously-skip-permissions
```

Rode as gerações em segundo plano/paralelo quando forem várias. Depois confira que o arquivo existe, abra a imagem para checar qualidade e converta para `.jpg`/`.webp` (~200–400 KB) se vier muito pesada. Se uma ferramenta falhar, tente a outra; se ambas falharem, use composição em CSS/SVG no lugar e avise o Igor.

## Checklist final
- [ ] Copiou o template; só `/deck/deck.css` + `/deck/deck.js` como motor (sem colar mecanismo).
- [ ] `<meta name="robots" content="noindex, nofollow">` e `<title>` no head.
- [ ] Caminhos de imagem relativos (`img/x.png`), todos existentes.
- [ ] Nenhum texto estourando 1600×900; títulos curtos; fonte de corpo ≥ 22px.
- [ ] Testado navegando do primeiro ao último slide, incluindo passos e visão geral.
- [ ] Publicado com o OK do Igor e link `https://igorcacerez.com.br/slide/<slug>` entregue.
