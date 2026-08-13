# Morse Translator ⇄ / Tradutor Morse ⇄

Bilingual (PT/EN) two-way Morse code translator in a single `index.html` file — no dependencies, no build step, opens straight in any browser.

Tradutor de código Morse bidirecional, bilíngue (PT/EN), num único arquivo `index.html` — sem dependências, sem build, abre direto no navegador.

---

## 🇧🇷 Português

### O que faz
- Traduz **texto → Morse** e **Morse → texto** ao vivo, enquanto você digita.
- Suporta letras, números e pontuação básica (`. , ? ! / ( ) & : ; = + - _ " $ @`).
- Aceita acentos em português (á, ã, ç, õ...) convertendo para a letra base.
- **Toca o Morse** com bipes reais via Web Audio API, com velocidade ajustável (5–35 WPM, padrão PARIS).
- Toggle **PT/EN** que troca toda a interface.
- Tabela de referência do alfabeto Morse na tela.

### Como usar
1. Abra o `index.html` no navegador.
2. Digite na caixa **Texto** — o **Morse** aparece automaticamente (e vice-versa).
3. Clique **▶ Tocar** para ouvir os bipes; ajuste a velocidade em WPM.
4. Use **Limpar** para zerar e o botão **PT/EN** para trocar o idioma.

### Como rodar
Nenhuma instalação. É só abrir o arquivo `index.html` com duplo clique.

---

## 🇺🇸 English

### What it does
- Translates **text → Morse** and **Morse → text** live as you type.
- Supports letters, numbers and basic punctuation (`. , ? ! / ( ) & : ; = + - _ " $ @`).
- Accepts Portuguese accents (á, ã, ç, õ...) by folding them to the base letter.
- **Plays the Morse** as real beeps via the Web Audio API, with adjustable speed (5–35 WPM, PARIS standard).
- **PT/EN** toggle that switches the whole interface.
- On-screen Morse alphabet reference.

### How to use
1. Open `index.html` in your browser.
2. Type in the **Text** box — the **Morse** fills in automatically (and vice-versa).
3. Click **▶ Play** to hear the beeps; adjust the speed in WPM.
4. Use **Clear** to reset and the **PT/EN** button to switch language.

### How to run
No install needed. Just open `index.html` with a double-click.

---

## Features / Recursos
- Single file, zero dependencies / Arquivo único, zero dependências
- No `localStorage`/`sessionStorage` — in-memory only / Sem armazenamento no navegador — só memória
- Web Audio beeps at PARIS-standard timing / Bipes Web Audio no padrão PARIS
- Fully bilingual UI / Interface totalmente bilíngue

## License / Licença
MIT — Copyright © 2026 Jonathan Ferreira Soares. See `LICENSE`.
