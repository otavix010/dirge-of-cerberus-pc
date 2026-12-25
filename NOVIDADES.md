# Novidades do port

O Otavix Launcher mostra este arquivo na página "Novidades" do jogo. Cada atualização tem um título
"## <data> · <versão>" e o texto em português (### pt) e inglês (### en). As mais novas ficam em cima.

## 25/12/2026 · 0.1.7
### pt
- **Save state:** carregar um estado podia deixar a imagem parada para sempre, com o som tocando. Corrigido. Os estados salvos nas versões anteriores não carregam nesta: salve de novo depois de atualizar. O salvamento do próprio jogo continua valendo.
- **Linux:** a geometria era gerada para o modo lento; agora sai igual à do Windows. O jogo é gerado de novo na atualização.
- **Save state:** um pedido feito durante um vídeo lento agora é recusado, com aviso na tela; antes podia gravar um estado que ficava parado ao ser carregado.
### en
- **Save state:** loading a state could freeze the picture for good while the sound kept playing. Fixed. States saved in earlier versions do not load in this one: save again after updating. The game's own saves still work.
- **Linux:** the geometry code was generated for the slow mode; it now matches the Windows version. The game is generated again when you update.
- **Save states:** a save requested during a slow video is now refused, with an on-screen notice; it could previously store a state that froze when loaded.
### es
- **Save state:** cargar un estado podía dejar la imagen detenida para siempre, con el sonido sonando. Corregido. Los estados guardados en versiones anteriores no cargan en esta: guarda de nuevo después de actualizar. Las partidas guardadas del propio juego siguen sirviendo.
- **Linux:** la geometría se generaba para el modo lento; ahora sale igual que en Windows. El juego se genera de nuevo al actualizar.
- **Estados guardados:** si pides guardar durante un vídeo lento, ahora se rechaza con un aviso en pantalla; antes podía guardarse un estado que se quedaba parado al cargarlo.

## 24/12/2026 · 0.1.6
### pt
- **Gerador:** quando falta o Visual Studio Build Tools ou o Windows SDK, a mensagem do gerador agora aparece em português, inglês e espanhol.
### en
- **Generator:** when Visual Studio Build Tools or the Windows SDK is missing, the generator message now appears in Portuguese, English and Spanish.
### es
- **Generador:** cuando falta Visual Studio Build Tools o el Windows SDK, el mensaje del generador ahora aparece en portugués, inglés y español.

## 22/12/2026 · 0.1.5
### pt
- **Gerador:** nas compilações longas, o aviso "ainda compilando" passa a mostrar o uso de processador e de memória do compilador e a memória livre do PC (no Windows).
- **Gerador:** ao escolher uma ISO que não tem o jogo, a mensagem agora explica o que houve e qual disco usar.
- **Gerador:** se o executável do jogo sumir da pasta do disco extraído, o gerador percebe e extrai o disco de novo.
- **Linux:** as ferramentas de compilação que não estiverem mais na pasta pessoal são refeitas na mesma tentativa.
### en
- **Generator:** during long compilations, the "still compiling" notice now shows the compiler's processor and memory use and the PC's free memory (on Windows).
- **Generator:** when the chosen ISO does not contain the game, the message now explains what happened and which disc to use.
- **Generator:** if the game's executable goes missing from the extracted disc folder, the generator notices and extracts the disc again.
- **Linux:** build tools no longer present in the home folder are set up again in the same attempt.
### es
- **Generador:** en las compilaciones largas, el aviso "todavía compilando" ahora muestra el uso de procesador y de memoria del compilador y la memoria libre del PC (en Windows).
- **Generador:** al elegir una ISO que no contiene el juego, el mensaje ahora explica qué pasó y qué disco usar.
- **Generador:** si el ejecutable del juego desaparece de la carpeta del disco extraído, el generador lo detecta y extrae el disco de nuevo.
- **Linux:** las herramientas de compilación que ya no estén en la carpeta personal se vuelven a preparar en el mismo intento.

## 13/12/2026 · 0.1.4
### pt
- **Motor PS2 0.1.46:** o relógio dos temporizadores do console deixa de perder tiques quando o PC compensa um atraso, e o gerador de números aleatórios do processador vetorial (VU0) passa a ser um só para o jogo todo, como no console (antes cada thread tinha o seu). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.46:** the console timers no longer drop ticks when the PC catches up after a delay, and the vector unit (VU0) random number generator is now a single one for the whole game, as on the console (each thread used to have its own). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.46:** los temporizadores de la consola ya no pierden tics cuando el PC recupera un retraso, y el generador de números aleatorios del procesador vectorial (VU0) pasa a ser uno solo para todo el juego, como en la consola (antes cada hilo tenía el suyo). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 13/12/2026 · 0.1.3
### pt
- **Beta:** o port sai de "em desenvolvimento" para beta no Windows e no Linux / SteamOS: abertura, menus, prólogo e capítulo seguinte com imagem e som; o salvamento pelo cartão de memória (inclusive o temporário do menu de pausa) e o save state salvam e carregam.
- **Processador de geometria (VU1) nativo:** o gerador traduz os microprogramas do VU1 do jogo para código nativo (antes rodavam num interpretador). No PC de teste o jogo fica nos 30 fps dele também na ação (antes ~20 no prólogo).
- **Motor PS2 0.1.45:** o motor passa a ler o processador de geometria (VU1) também de arquivos do disco, lê imagens da parte gráfica pelo canal de vídeo sem travar e corrige a leitura de arquivos do disco. Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **Beta:** the port moves from "in development" to beta on Windows and Linux / SteamOS: intro, menus, prologue and the next chapter with picture and sound; memory card saves (including the pause menu's temporary save) and save states save and load.
- **Native geometry processor (VU1):** the generator translates the game's VU1 microprograms into native code (they used to run in an interpreter). On the test PC the game stays at its 30 fps in action too (it was ~20 in the prologue).
- **PS2 engine 0.1.45:** the engine can now read the geometry processor (VU1) code from the disc's files too, reads images back from the graphics chip through the video channel without stalling, and fixes reading files from the disc. In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Beta:** el port pasa de "en desarrollo" a beta en Windows y Linux / SteamOS: introducción, menús, prólogo y el capítulo siguiente con imagen y sonido; el guardado en la tarjeta de memoria (incluido el temporal del menú de pausa) y los save states guardan y cargan.
- **Procesador de geometría (VU1) nativo:** el generador traduce los microprogramas del VU1 del juego a código nativo (antes iban en un intérprete). En el PC de prueba el juego se mantiene en sus 30 fps también en la acción (antes ~20 en el prólogo).
- **Motor PS2 0.1.45:** el motor ahora también lee el código del procesador de geometría (VU1) de los archivos del disco, lee imágenes de la parte gráfica por el canal de vídeo sin trabarse y corrige la lectura de archivos del disco. En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 08/12/2026 · 0.1.2
### pt
- **Motor PS2 0.1.43:** o motor ganha o que o Onimusha 3 precisou para rodar: blocos de código que o jogo carrega do disco, correções no processador de entrada e saída (IOP), na comunicação com ele (SIF), nos vídeos (IPU/MPEG) e nas transferências de memória (DMA). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.43:** the engine gains what Onimusha 3 needed to run: code blocks the game loads from the disc, and fixes to the input/output processor (IOP), its communication channel (SIF), video playback (IPU/MPEG) and memory transfers (DMA). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.43:** el motor gana lo que Onimusha 3 necesitó para funcionar: bloques de código que el juego carga del disco, y correcciones en el procesador de entrada y salida (IOP), en su comunicación (SIF), en los videos (IPU/MPEG) y en las transferencias de memoria (DMA). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 07/12/2026 · 0.1.1
### pt
- **Linux / SteamOS:** o jogo passou no nosso teste no Linux, no mesmo estágio do Windows (em desenvolvimento). Ele pode ser gerado com `scripts/linux/gerar.sh --iso <a sua ISO>` e jogado pelo Proton com `jogar.sh`. Testamos num portátil com Linux (Legion Go S): gera do zero, passa pela abertura e pelo menu, joga o prólogo, tem som, e o salvamento temporário e o save state salvam e carregam. Nas cenas de ação o portátil fica em ~13 quadros por segundo. Use o GE-Proton (testado: GE-Proton 11).
- **Som no Windows:** conferido nos testes (abertura, menus e prólogo).
- **README:** atualizado com o estado atual, as plataformas e o desempenho medido.
### en
- **Linux / SteamOS:** the game passed our Linux test, at the same stage as Windows (in development). It can be generated with `scripts/linux/gerar.sh --iso <your ISO>` and played through Proton with `jogar.sh`. We tested on a Linux handheld (Legion Go S): it generates from scratch, gets through the intro and the menu, plays the prologue, has sound, and the temporary save and save states save and load. In action scenes the handheld runs at about 13 frames per second. Use GE-Proton (tested: GE-Proton 11).
- **Sound on Windows:** checked in testing (intro, menus and prologue).
- **README:** updated with the current state, the platforms and the measured performance.
### es
- **Linux / SteamOS:** el juego pasó nuestra prueba en Linux, en la misma etapa que Windows (en desarrollo). Se puede generar con `scripts/linux/gerar.sh --iso <tu ISO>` y jugar por Proton con `jogar.sh`. Lo probamos en una portátil con Linux (Legion Go S): se genera desde cero, pasa la introducción y el menú, se juega el prólogo, tiene sonido, y el guardado temporal y el save state guardan y cargan. En las escenas de acción la portátil va a unos 13 cuadros por segundo. Usa GE-Proton (probado: GE-Proton 11).
- **Sonido en Windows:** comprobado en las pruebas (introducción, menús y prólogo).
- **README:** actualizado con el estado actual, las plataformas y el rendimiento medido.

## 06/12/2026 · 0.1.0
### pt
- **Jogável no Windows (em desenvolvimento):** abertura, menus, prólogo e o capítulo seguinte rodam com o motor PS2 0.1.41; nos testes, salvar (inclusive o salvamento temporário do menu de pausa) e carregar pelo cartão de memória funcionaram. Ainda em teste: som, Linux e a velocidade nas cenas de ação (cerca de 20 quadros por segundo).
- O gerador acrescenta ao executável o código que o jogo descompacta do KEL.DAT e usa ajustes próprios do motor para este jogo (USB do IOP, memória do IOP e o modo MFIFO do DMA).
### en
- **Playable on Windows (in development):** intro, menus, the prologue and the next chapter run with PS2 engine 0.1.41; in testing, saving (including the pause menu's temporary save) and loading from the memory card worked. Still being tested: sound, Linux and speed in action scenes (about 20 frames per second).
- The generator adds to the executable the code the game unpacks from KEL.DAT and uses engine settings specific to this game (IOP USB, IOP memory and the DMA MFIFO mode).
### es
- **Jugable en Windows (en desarrollo):** la introducción, los menús, el prólogo y el capítulo siguiente funcionan con el motor PS2 0.1.41; en las pruebas, guardar (incluido el guardado temporal del menú de pausa) y cargar desde la tarjeta de memoria funcionaron. Aún en prueba: sonido, Linux y la velocidad en las escenas de acción (unos 20 cuadros por segundo).
- El generador añade al ejecutable el código que el juego descomprime de KEL.DAT y usa ajustes del motor propios de este juego (USB del IOP, memoria del IOP y el modo MFIFO del DMA).

## 06/11/2026 · 0.0.2
### pt
- O port vai usar o **motor PS2 próprio** do projeto (tradutor e runtime feitos aqui), que o gerador vai baixar pronto.
### en
- The port will use the project's **own PS2 engine** (translator and runtime made here), which the generator will download prebuilt.

## 26/10/2026 · 0.0.1
### pt
- **Página criada.** O port ainda vai começar: primeiro estamos fortalecendo a base comum dos ports de PS2 com os quatro primeiros jogos. Você vai precisar da ISO da versão europeia (SLES-54185).
### en
- **Page created.** The port has not started yet: we are first strengthening the shared PS2 base with the first four games. You will need the European release ISO (SLES-54185).
