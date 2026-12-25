<h1 align="center">Dirge of Cerberus: Final Fantasy VII — port nativo para PC</h1>

<p align="center"><i>Dirge of Cerberus: Final Fantasy VII (PS2, NTSC-U SLUS-21419): port nativo para PC por recompilação estática (PS2Recomp). Beta.</i></p>

<p align="center">
  <a href="https://github.com/otavix010/dirge-of-cerberus-pc/commits/main"><img alt="Última atualização" src="https://img.shields.io/github/last-commit/otavix010/dirge-of-cerberus-pc?label=%C3%BAltima%20atualiza%C3%A7%C3%A3o"></a>
  <a href="https://github.com/otavix010/otavix-launcher/releases/latest"><img alt="Baixar o Otavix Launcher" src="https://img.shields.io/badge/Otavix%20Launcher-baixar-b00020"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-0078d4">
  <img alt="Linux / SteamOS: beta" src="https://img.shields.io/badge/Linux%20%2F%20SteamOS-beta-e0a000">
  <img alt="Beta" src="https://img.shields.io/badge/situa%C3%A7%C3%A3o-beta-f5a623">
</p>

<p align="center">
  <a href="#estado-atual-beta">Estado atual: beta</a> ·
  <a href="#plataformas">Plataformas</a> ·
  <a href="#desempenho-medido">Desempenho</a> ·
  <a href="#como-gerar">Como gerar</a> ·
  <a href="#perguntas-frequentes">Perguntas frequentes</a> ·
  <a href="#licença-e-créditos">Licença e créditos</a> ·
  <a href="#english-summary">English</a>
</p>

> **Projeto de fãs, sem fins lucrativos.** *Final Fantasy VII* e *Dirge of Cerberus* são marcas registradas da Square Enix; este projeto não tem relação com a Square Enix. Este repositório **não contém o jogo**: você vai precisar da **sua própria cópia** do DVD (a versão americana, **SLUS-21419**).

Port nativo para PC por **recompilação estática** com o motor PS2 próprio do projeto, no mesmo esquema dos outros ports de PlayStation 2 do Otavix: o seu PC gera e compila o jogo a partir da sua ISO.

## Estado atual: beta

Jogável nos nossos testes. Com o motor 0.1.47, no Windows: abertura, menus, a primeira luta do prólogo, pausa e Game Over rodam com imagem e som, e o salvamento temporário do menu de pausa salva e carrega. O capítulo seguinte só foi visto com o motor 0.1.45. No Linux / SteamOS o save state salva e carrega. O processador de geometria (VU1) roda como código nativo, e no PC 1 a primeira luta fica em uns 35 quadros por segundo. Ainda em teste: as fases mais adiante e a velocidade em PCs mais fracos (veja [Desempenho medido](#desempenho-medido)). As novidades ficam em `NOVIDADES.md`.

## Plataformas

| | **Windows** | **Linux / SteamOS** |
|---|---|---|
| Situação | **beta** (este port) | **beta** (pelo Proton) |
| Como jogar | `gerar.cmd` e `jogar.cmd` | `scripts/linux/gerar.sh --iso <sua ISO>` e `jogar.sh` |

## Desempenho medido

FPS no motor publicado, sem a resolução interna (1x). **Só colocamos o que foi medido**; as demais máquinas ainda não foram testadas com este jogo.

| Máquina | CPU | GPU | FPS |
|---|---|---|---|
| **PC 1** | Ryzen 7 9800X3D | RTX 5080 | 30 nos menus e vídeos; uns 35 na primeira luta (prólogo) |
| **PC 2** | Core i5-11400F | RX 9060 XT | não medido |
| **Notebook** | Core i5-10300H (4/8) | GTX 1650 | não medido |
| **Portátil** | Legion Go S (Linux) | Radeon 780M | roda pelo Proton: ~12 na primeira luta (prólogo), com limite de 10 W |

## Como gerar

**1. O que você precisa ter:** a sua cópia do *Dirge of Cerberus* **americano** (SLUS-21419, Redump **"Dirge of Cerberus - Final Fantasy VII (USA)"**) como imagem **.iso** do DVD. O gerador confere o executável do jogo pelo hash: outras versões não servem.

**2. No Windows**, instale as ferramentas (uma vez só), num terminal:
```
winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.CMake.Project --includeRecommended"
```
Baixe este repositório (botão *Code > Download ZIP*, ou `git clone`) numa pasta **sem espaços no caminho**, deixe uns 5 GB livres, clique duas vezes em **`gerar.cmd`**, escolha a ISO e jogue com **`jogar.cmd`**. O gerador baixa sozinho o motor do port (pacote pronto, conferido pelo SHA-256) e o FFmpeg (LGPL).

**3. No Linux / SteamOS**, instale o GE-Proton na Steam (testado: GE-Proton 11; outros Proton podem funcionar, mas não foram testados) e abra a Steam uma vez; depois gere com `scripts/linux/gerar.sh --iso <sua ISO>` e jogue com `jogar.sh`. Na primeira vez o gerador baixa as ferramentas de compilação (o LLVM e o SDK do Windows); quem já gerou outro port não baixa de novo.

## Perguntas frequentes

**Este repositório tem o jogo?** Não. Você precisa da sua própria cópia do DVD; o gerador monta o port no seu PC a partir da sua ISO.

**Roda no Linux ou no SteamOS?** Sim, pelo Proton, no mesmo estágio do Windows (beta). Testamos num portátil com Linux (Legion Go S): gera do zero, joga, tem som, o salvamento temporário e o save state salvam e carregam. Na primeira luta o portátil fica em ~12 quadros por segundo, com limite de 10 W.

**A ação roda a quantos quadros por segundo?** No PC 1, uns 35 na primeira luta. Antes ficava em ~20 porque o processador de geometria (VU1) rodava num interpretador; desde o motor 0.1.45 o gerador o traduz para código nativo.

## Licença e créditos

- **O nosso código**: [MIT](LICENSE); os avisos do motor e de marcas estão em [AVISOS.md](AVISOS.md).
- **O motor do port** (o motor PS2 próprio do projeto, que o gerador baixa pronto) não é coberto pela licença MIT; os avisos de terceiros dele ficam no `TERCEIROS.txt` do pacote.
- *Final Fantasy VII* e *Dirge of Cerberus* são marcas registradas da Square Enix. Este é um projeto de fãs, sem fins lucrativos, sem relação com a Square Enix nem endossado por ela.

**Como é feito:** o Otavix é um projeto de fãs, sem fins lucrativos, desenvolvido com a ajuda de assistentes de IA (Claude, da Anthropic), que escrevem e testam boa parte do código sob a direção do autor. Cada versão passa por testes antes de ser publicada, e os reports dos jogadores entram no mesmo ciclo.

## English summary

A **native PC port** of *Dirge of Cerberus: Final Fantasy VII* (PlayStation 2, 2006) by **static recompilation** with the project's own PS2 engine. **Beta**, playable in our tests. With engine 0.1.47 on Windows we tested the intro, menus, the first fight of the prologue, pause and Game Over, with sound, and saving and loading the pause menu's temporary save; the next chapter was only seen with engine 0.1.45. On Linux / SteamOS save states save and load. You will need your own copy of the **American** release (SLUS-21419, Redump "Dirge of Cerberus - Final Fantasy VII (USA)") as an .iso. *Final Fantasy VII* and *Dirge of Cerberus* are trademarks of Square Enix; this is a non-commercial fan project, not affiliated with or endorsed by Square Enix.

**Platforms:** Windows 10/11 (install Visual Studio 2022 Build Tools with C++ and CMake, then run `gerar.cmd` and play with `jogar.cmd`), and Linux / SteamOS through Proton at the same stage (beta; tested with GE-Proton 11, other Proton versions may work but were not tested; install it in Steam, then generate with `scripts/linux/gerar.sh --iso <your ISO>` and play with `jogar.sh`). Measured: 30 fps in menus and videos and about 35 in the first fight on PC 1 (Ryzen 7 9800X3D, RTX 5080); about 12 in the first fight on a Linux handheld (Legion Go S) at 10 W. Machines not listed are not measured yet.

**How it is made:** Otavix is a non-profit fan project developed with the help of AI assistants (Anthropic's Claude), which write and test much of the code under the author's direction. Every release is tested before it is published, and player reports feed the same loop.
