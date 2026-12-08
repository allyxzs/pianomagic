# 🎹✨ PianoMagic

> **Aprenda teclado jogando.** Um app web para treinar piano no navegador — com a **Mrs. Magic** em modo notas caindo, treino de escalas e acordes, metrônomo e som de piano sintetizado. Sem downloads, sem cadastro: só abrir e tocar.

![PianoMagic — Mrs. Magic em modo notas caindo](assets/demo.gif)

<p align="center">
  <img src="https://img.shields.io/badge/HTML_CSS_JS-ff5c8a?style=for-the-badge" alt="HTML CSS JS">
  <img src="https://img.shields.io/badge/zero-dependências-4ade80?style=for-the-badge" alt="Zero dependências">
  <img src="https://img.shields.io/badge/pt--BR-100%25-ffd166?style=for-the-badge" alt="pt-BR">
</p>

## ✨ O que é

O **PianoMagic** nasceu de uma aula de teclado: a EDITH ensinou a Allyson a tocar **Mrs. Magic** (Strawberry Guy) numa versão simplificada em **Dó maior** — e esse app transforma aquela aula num jogo.

- 🎵 **Mrs. Magic em modo notas caindo** — o baixo toca sozinho e você toca o arpejo da mão direita nas notas que descem. Perfeito, Bom ou Erro, combo, pontos, estrelas e recorde salvo no navegador.
- 🎹 **Modo livre** — um piano virtual de 2 oitavas (C4–B5) com som de piano sintetizado, teclado do computador, metrônomo, pedal (sustain) e detecção de acordes.
- 🎯 **Treino de escalas** — Dó maior, Sol maior, Fá maior, Lá menor e Dó pentatônica, com as notas acesas no teclado e o modo **Adivinhe a nota** para treinar o ouvido (10 rodadas).
- 🎼 **Treino de acordes** — C, G, Am, F, Cm9, Dm, Em e D: veja, ouça e toque o acorde completo no teclado.
- 💡 **A aula inteira dentro do app** — os 5 acordes, a progressão, o arpejo e o treino em 3 passos, na aba **Como tocar**.
- 🦉 **Mascote Lia** — a Lia, do Lia Adventure, acompanha você (e comemora quando você bate o recorde!).

## 🖼️ Prints

| Modo livre | Mrs. Magic |
|---|---|
| ![Modo livre](assets/print-menu.png) | ![Mrs. Magic](assets/print-musica.png) |

| Treino | Resultado |
|---|---|
| ![Treino de escalas](assets/print-treino.png) | ![Resultado com 3 estrelas](assets/print-resultado.png) |

## 🚀 Como usar

Só abrir o `index.html` no navegador — ou acessar a versão publicada no GitHub Pages:

👉 **https://allyxzs.github.io/pianomagic/**

Não precisa instalar nada. Funciona no computador e no celular.

### 🎹 Teclas do computador

| Tecla | Nota | Tecla | Nota |
|---|---|---|---|
| A | Dó (C4) | W | Dó# |
| S | Ré (D4) | E | Ré# |
| D | Mi (E4) | T | Fá# |
| F | Fá (F4) | Y | Sol# |
| G | Sol (G4) | U | Lá# |
| H | Lá (A4) | O | Dó# (C#5) |
| J | Si (B4) | P | Ré# (D#5) |
| K L ; | Dó5 Ré5 Mi5 | Z / X | Oitava − / + |

No celular, toque direto nas teclas do piano virtual.

## 🎵 Mrs. Magic — a música do jogo

Versão simplificada em **Dó maior**, 66 BPM, 4/4 — a mesma da aula. Cada acorde dura um compasso: o **baixo toca sozinho** no começo do compasso e **você toca o arpejo** da mão direita.

| Parte | Progressão | Letra |
|---|---|---|
| Verso | Cm9 \| G \| Am \| F | *Mrs. Magic to and fro…* |
| Refrão | C \| G \| Am \| F (repete) | *I don't know what I'm doing here…* |

**Velocidades:** 50 BPM (devagar, pra treinar) · 66 BPM (original) · 80 BPM (desafio).

**Pontuação:** Perfeito = 100 pts · Bom = 50 pts · 3 estrelas com 95% de precisão ou mais. O recorde fica salvo no navegador.

### Os 5 acordes da aula

- **C (Dó maior):** esquerda Dó · direita Dó – Mi – Sol
- **G (Sol maior):** esquerda Sol · direita Sol – Si – Ré
- **Am (Lá menor):** esquerda Lá · direita Lá – Dó – Mi
- **F (Fá maior):** esquerda Fá · direita Fá – Lá – Dó
- **Cm9 (Dó menor com nona):** esquerda Dó · direita Dó – Mi♭ – Sol – Ré

O Mi♭ é a única tecla preta — a preta entre o Ré e o Mi. E o segredo do som sonhador: não toque o acorde seco, **arpeje** subindo e descendo e segure o pedal.

## 🛠️ Tecnologias

- **HTML + CSS + JavaScript** — um único arquivo `index.html`, **zero dependências** (só a fonte do Google Fonts, com fallback).
- **WebAudio API** — piano sintetizado (3 osciladores por nota, envelope de piano) e metrônomo, sem nenhum arquivo de áudio.
- **Canvas** — as notas que caem no modo música, com julgamento por relógio de áudio (não trava se a aba perder o foco — o jogo pausa sozinho).
- **localStorage** — recorde da Mrs. Magic salvo no navegador.

## 📁 Estrutura

```
pianomagic/
├── index.html          # o app inteiro (piano, jogo, treino, aula)
├── README.md
└── assets/
    ├── demo.gif            # gameplay real da Mrs. Magic
    ├── print-menu.png      # modo livre
    ├── print-musica.png    # notas caindo
    ├── print-treino.png    # treino de escalas
    └── print-resultado.png # tela de resultado
```

## 🧪 Testado

Verificado com navegador headless, zero erros de JavaScript:

- Piano virtual: clique, toque e teclas do computador tocam as notas certas
- Detecção de acorde (Dó maior formado com Dó + Mi + Sol)
- Metrônomo liga/desliga e muda o BPM
- Mrs. Magic completa do início ao fim: 96 notas, julgamento Perfeito/Bom/Erro, combo, estrelas e recorde
- Treino de escalas (8 teclas acesas, quiz de 10 rodadas) e de acordes (acorde completo reconhecido)

## 🎼 E a versão original?

Quando a versão simplificada estiver confortável, a original usa os mesmos graus em **Mi bemol**: `Eb – Ab – Fm – Abm – B – Gb`, com Eb maj7 e Abm7 no meio — aí entram as teclas pretas e os acordes mais cheios, tipo o Ebmaj9 da introdução.

---

<p align="center"><b>PianoMagic 🎹✨</b> — feito com 💜 pela EDITH para a Allyson<br>
Mrs. Magic © Strawberry Guy · aqui na versão simplificada em Dó maior, para estudo</p>
