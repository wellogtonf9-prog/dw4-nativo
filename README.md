<div align="center">

# 🦖 DW4 Nativo

**Digimon World 4 (PS2) rodando como programa nativo do Windows, em português, com texturas HD, controles de PC e online para até 4 amigos.**

![Status](https://img.shields.io/badge/status-jogável-3ddc97) ![Plataforma](https://img.shields.io/badge/Windows-nativo-0078D6?logo=windows&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white) ![Idioma](https://img.shields.io/badge/idioma-PT--BR-009c3b) ![Jogadores](https://img.shields.io/badge/jogadores-até%204-6c4cff)

*Vitrine de um projeto pessoal de fã. Este repositório não tem código-fonte nem arquivos do jogo.*

</div>

---

## A ideia

Digimon World 4 foi um jogo que marcou minha infância, mas na época eu jogava sem entender o inglês. Este projeto pega a minha cópia do disco de PS2 e transforma em um jogo de PC de verdade: abre por um ícone na área de trabalho, roda em tela cheia e widescreen, fala português e dá para jogar com os amigos pela internet.

Não é um emulador comum. O código do processador principal do PS2 é **recompilado estaticamente** de MIPS para C++ e compilado como um `.exe` do Windows; só o resto do console é emulado.

## O que já funciona

| | Recurso | Detalhe |
|---|---|---|
| 🖥️ | **Executável nativo** | O jogo roda como `DW4.exe`, sem PCSX2. Sessões de teste de mais de 15 minutos sem travar |
| 🇧🇷 | **Português do Brasil** | Versão do disco com os textos traduzidos |
| 📐 | **Widescreen e alta resolução** | Tela 16:9 e resolução interna ajustável até cerca de 1920x1344 (3x o original) |
| 🎨 | **Pacote de texturas HD** | 1.699 texturas substituídas, carregadas por cima das originais (dá para desligar com uma linha) |
| 🎮 | **Controles de PC** | WASD, mouse para atacar, defender e girar a câmera, teclas trocáveis dentro do jogo (F1 > Change Keys) e menu rápido |
| ⚔️ | **Golpes em uma tecla** | Golpe giratório e investida, que no controle exigem combinação, ganharam atalho próprio |
| 👥 | **Cooperativo local até 4** | Jogador 1 no teclado e os outros em controles, ou todos em controles |
| 🌐 | **Online até 4** | Um cria a sala e os amigos entram pelo endereço dele (funciona com Radmin VPN ou Tailscale, sem abrir porta no roteador) |
| 📦 | **Instalador e ícone** | Instala com um clique e cria atalho na área de trabalho |
| 🔄 | **Atualização automática** | Baixa só a diferença do executável (patch binário) e confere cada arquivo por SHA-256 antes de aplicar |
| 📖 | **Guia de evoluções** | Página com as digivoluções para consultar durante o jogo |
| 🌱 | **Primeiros passos** 🆕 | Dicas curtas que somem quando o jogador faz o que elas pedem, lembretes de teclas e uma tela "Como jogar" (H) para teclado e controle |
| 🧭 | **Seta do objetivo** 🆕 | O minimapa aponta a saída que leva à próxima missão da história |
| ✨ | **Visual único** 🆕 | Mesma letra, painéis e ícones no jogo, nos menus e na janela de abertura |
| 💾 | **Espaços para salvar** 🆕 | Seis espaços com foto, nível, fase e hora, e três salvamentos automáticos |
| 🗺️ | **Minimapa e bestiário** | Mapa no canto da tela e registro dos inimigos já encontrados |
| 🧾 | **Ficha, diário e conquistas** | Atributos, perícias, afinidade, objetivo da história, missões e 27 conquistas |
| 🤝 | **Companheiro** | O computador joga com o segundo jogador para quem está sozinho |
| 🔐 | **Contas com aprovação** | Cada amigo tem login próprio, o dono aprova e escolhe o que liberar para cada um |

## Evoluções no meio da luta

Nos modos de desafio (boss rush, arena por ondas e desafio do dia) o Digimon evolui na hora, sem tela de carregamento, seguindo as linhas do anime:

| Inicial | Linha |
|---|---|
| **Agumon** | Greymon → MetalGreymon → WarGreymon |
| **Gabumon** | Garurumon → WereGarurumon → MetalGarurumon |
| **Veemon** | ExVeemon → Paildramon → Imperialdramon FM → PM |
| **Guilmon** | Growlmon → WarGrowlmon → Gallantmon → Crimson Mode |
| **Dorumon** | Dorugamon → DoruGreymon → Alphamon |
| **Terriermon** 🆕 | Gargomon → Rapidmon → MegaGargomon |
| **Renamon** 🆕 | Kyubimon → Taomon → Sakuyamon |
| **Impmon** 🆕 🔒 | Beelzemon → Beelzemon Blast Mode |
| **Patamon** 🆕 🔒 | Angemon → MagnaAngemon → Seraphimon |
| **Palmon** 🆕 🔒 | Togemon → Lillymon → Rosemon |
| **Tentomon** 🆕 🔒 | Kabuterimon → MegaKabuterimon → HerculesKabuterimon |
| **Salamon** 🆕 🔒 | Gatomon → Angewomon → Ophanimon |
| **Gaomon** 🆕 🔒 | Gaogamon → MachGaogamon → MirageGaogamon |
| **Lopmon** 🆕 🔒 | Turuiemon → Antylamon → Cherubimon |
| **Monodramon** 🆕 🔒 | Strikedramon → Cyberdramon → Justimon |

🔒 libera cumprindo uma missão da história.

- **Nada vem de graça:** cada etapa pede nível, vitórias, chefe ou missão, e uma barra que só enche lutando.
- **Golpes próprios:** três por evolução, tirados do anime, como Terra Force, Fox Fire e Desperado Blaster.
- **Armas e afinidade:** os humanoides seguram a arma equipada, quem não tem como segurar luta com o corpo, e cada um rende mais com a sua arma preferida.
- **Cena de evolução:** clarão, som e o nome da nova forma em até um segundo e meio, sem parar a luta.
- **Quinze iniciais:** a tela de escolha do jogo original só tem quatro. Os onze novos pedem o Digimon Story Cyber Sleuth instalado no mesmo PC.

A história principal continua com o ritmo e a dificuldade originais.

## Como é montado

```mermaid
flowchart LR
    A[Disco de PS2<br/>cópia pessoal] --> B[Extração e patches<br/>tradução + widescreen]
    B --> C[Recompilação estática<br/>MIPS R5900 → C++]
    C --> D[Runtime nativo<br/>vídeo, áudio, entrada]
    D --> E[DW4.exe]
    T[Texturas HD] --> D
    N[Netplay<br/>até 4 jogadores] --> D
    K[Controles de PC<br/>teclado e mouse] --> D
    E --> I[Instalador + atualizador<br/>patches por SHA-256]
```

**Base:** [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp), de exoteric33, que transforma um disco de PS2 em programa nativo por recompilação estática.

**O que mudei na base**:

- **Rede:** módulo de netplay novo, com sala, entrada de jogadores e sincronização para até 4.
- **Entrada:** mapa de teclas pensado para o DW4, câmera no mouse, golpes em atalho e suporte a multitap (vários controles).
- **Interface:** menu rápido (F1) com troca de teclas e cartão de controles, tela de ajuda, dicas, minimapa com objetivo, barra de técnicas, ficha e bestiário.
- **Regras novas:** desafios, evolução na luta, golpes, afinidade e companheiro, chamando as funções do próprio jogo.
- **Vídeo:** ajustes no renderizador do GS para escala interna e carregamento de texturas HD.
- **Janela:** tela cheia, widescreen e escolha de modo de entrada.

## Próximos passos

Na ordem em que pretendo fazer:

- [ ] Iniciais novos também no online
- [ ] Bestiário com onde cada inimigo aparece e o que solta
- [ ] Barra de carga do ataque e melhor tempo por chefe
- [ ] Comparar armas antes de equipar, com prévia em 3D
- [ ] Nivelar amigos de níveis diferentes no online
- [ ] Sala sempre aberta: entrar e sair no meio da partida
- [ ] Vídeo de apresentação

## Pesquisa

Antes de começar, fiz um levantamento técnico do que já existe para o DW4: descompilação, ports de GameCube e Xbox, ferramentas de textura, editor de save, mapas de dados e uma fase secreta de desenvolvedor. Alguns projetos que ajudaram a entender o jogo:

- [DW4_Decomp](https://github.com/crashbashash/DW4_Decomp): descompilação da versão de PS2
- [DW4_PC](https://github.com/Dekirai/DW4_PC): port da versão de GameCube, com online
- [dw4-mods](https://github.com/Namek025/dw4-mods): ferramentas de textura e scripts
- [DigiAtlas](https://github.com/crashbashash/DigiAtlas): mapas, drops e status lidos do disco
- [DW4orge](https://github.com/crashbashash/DW4orge): editor de save

## Por que o código não está aqui

É um projeto pessoal, para jogar com os amigos. O código gerado pela recompilação vem do próprio jogo, e o jogo não é meu para distribuir. Esta página existe para mostrar o que foi feito e como.

---

> **Aviso:** projeto de fã, sem fins lucrativos e sem ligação com a Bandai Namco ou a Toei Animation. *Digimon* e *Digimon World 4* são marcas de seus donos. Este repositório não contém ISO, executável, código gerado a partir do jogo nem qualquer arquivo dele ou de outros jogos. Para jogar seria preciso ter a sua própria cópia original do jogo.

<div align="center">

Feito por [Wellington Ferreira](https://github.com/wellogtonf9-prog) · [Instagram](https://www.instagram.com/wellingtonf8/)

</div>
