# GTAVI — AndCity (Releases)

Repositório oficial de distribuição de binários e atualizações do **GTAVI (AndCity)** em modo *Click-and-Play*.

> [!IMPORTANT]
> Este pacote contém apenas o executável launcher (`GTAVI.exe`), os binários nativos, mods integrados e runtimes gráficos necessários. **Nenhum arquivo original do jogo (~209 GB) está incluído.** Basta colocar a pasta `game` dentro de `AndCity` (`C:\Games\AndCity\game`) ou apontar onde está `game_scarlett_master.exe` na primeira inicialização.

---

## Principais Recursos

- **`GTAVI.exe` Unificado + Auto-Update (Limpo e Sem Terminal):** Ponto único de entrada (sem `.cmd` e sem janela preta de terminal/CMD ao iniciar). Detecta automaticamente `AndCity\game` (ou `AndCity\game\scarlet`), prepara configurações, VC++ Runtime, primeira inicialização nativa e verifica atualizações no GitHub (`SHA-256` verificado), preservando `home\` e saves intactos. Não grava arquivos de log no dia a dia (ative apenas sob demanda com `GTAVI.exe --logs` ou `ANDCITY_LOGS=1`) e usa janelas nativas no estilo AndCity para perguntas ou alertas.
- **Chuva e Clima Dinâmico Ativados por Padrão:** Correções de chuva caindo no modo livre (`rain.rs` / `weather = rain`), alcance de neblina (`rain_range`) e progressão sazonal dinâmica (`weather.rs`) ligadas nativamente para todos.
- **Fluxo Integrado no Menu de Pausa + Menu AndCity Fullscreen:** Pelo Menu de Pausa, **`Menu AndCity`**, **`Mapa de Leonida`**, **`Conquistas`** e **`Homestead`** abrem diretamente no fluxo do jogo e retornam à pausa ao fechar (`Esc` / `B`), além da opção nativa **Sair** na aba *Jogo* e **Importar Save** posicionada logo acima de *Sair* dentro de **Pausa > Jogo**. Pressionar `F1` ou `F10` em jogo mantém o acesso rápido ao menu de sobreposição tradicional.
- **Mapa Interativo de Leonida (Tela Cheia + Sobreposição):** Pelo **Menu de Pausa > Mapa de Leonida**, abre o Atlas completo em **Tela Cheia** com renderização de alta resolução (cores oficiais Dia/Noite), regiões (`Vice City`, `Port Gellhorn`, `Lake Leonida`, etc.), busca (`/`), categorias (`LB`/`RB`), zoom (`LT`/`RT`), movimentação suave pelos dois analógicos, navegação D-Pad no HUD, **11.084 locais**, GPS ao vivo e teleporte direto; pela aba **`F1 > Mapa`**, mantém a sobreposição transparente sobre o jogo (com opção *Tela cheia* para expandir).
- **Importador de Saves & Conquistas (VODKA e larp-more-better) + Zero Saves Pessoais no Pacote:** Instalador e jogo já vêm 100% limpos (auditoria automática garante zero saves ou dados de Homestead pessoais empacotados). O instalador e o jogo oferecem importação guiada (com backup automático) trazendo saves e conquistas de instalações locais anteriores de **VODKA** (`<= 0.9.2`) e **larp-more-better** diretamente pelo **Menu de Pausa > Jogo > Importar Save** (acima de *Sair*) ou em `F1 > Dados de save > Importar save`, além de sincronização automática multi-loja (**Victory/Meritline**, **LMB**, **VODKA**, **ViceTrack**, **SumoNoir**) e reconhecimento de conquistas a partir de saves pré-existentes carregados.
- **DLSS 5 Neural Rendering (DLSSNR5) fora da Série RTX 50 & Pacote DLSS Completo:** Inclui módulo de compatibilidade (`dlss5-compat/nvngx_dlssnr.dll`) liberando o DLSS Neural Rendering também em GPUs RTX 20/30/40 compatíveis, além de trazer `nvngx_dlssg.dll` já integrado e sincronizado na pasta `dlss/` para nunca mais solicitar download do SDK da NVIDIA no GitHub ao iniciar (suporta também FSR 3.1/4, XeSS, V-Sync e Ultrawide).
- **Mod Homestead v0.5.0 Nativo + Atalho no Menu de Pausa & F1:** Compre casas, apartamentos, garagens, docas, oficinas e decore interiores abrindo diretamente pelo **Menu de Pausa > Homestead** ou pelo botão **Abrir Homestead** nas abas `Rápido` / `Ferramentas` (`F1` / `View + Menu`), além de `H` a pé ou `L3 + R3`.
- **Otimizado (`x86-64-v3`):** Compilado com instruções AVX2/FMA/BMI2 para menor latência na tradução D3D12/shaders (compatível com AMD Ryzen 1000+ e Intel Core 4ª geração+).
- **Modo Online & Tradução PT-BR:** Multiplayer cooperativo compatível com salas do Menyoo DX12 e interface completa em Português (`pt-BR`).

---

## Base do Projeto & Créditos

O **GTAVI (AndCity Nativo)** utiliza o projeto **Darner** (`git.gtahub.st/TrustNo1/Darner`, GPL-3.0-or-later) e suas atualizações como **base principal**, integrado e expandido com contribuições de toda a comunidade:

- **Base principal:** [Darner](https://git.gtahub.st/TrustNo1/Darner) (`TrustNo1`), **Hustler** (`CoinTosser`), **LarpCity** (`larpcity/larp`), **larp** (`CNF`), **recompdev/tequila**, **DropItLikeItsHot** (`RicerBoy/DropItLikeItsHot`), **clancy-larp** (`ka1qux`), **VIctory** e derivados, **VI-Patch**, **larp-more-better**, **XCL**.
- **Frame Generation, RDNA & Input Avançado:** **Vodka** (`skuza`, até <= 0.9.2), **vodka-fw** (`tomk134`), **reflex2-framewarp-reshade** (`chasmlol`), **dualsense-ps5-parity** (`Chris346logo`), **SAxense** (`Sdore`), **ImpulseTriggersVI** (`okone1995`), **DriveLab**, **gta6master**.
- **Controles PC, Conquistas, Trainer & Online:** **TrueKeys** (`FiveNine` + ícones Kenney CC0 e fonte DejaVu Sans Bold), **Meritline** (`SumoNoir` / `iamdopamine`), **worldsmith by worldsmithh** (`WorldSmithTrainerVI` — arte original por Cavs; hashes VISE), **Menyoo DX12** (`joeplenty`).
- **Mods & Mapa Integrados:** **Homestead** (`seven`, com `mod-sdk` por `jack`, `Home-Sweet-Home`, `Kerosene` por `ACDevkit`, `vicehook` por `0x000NULL`, `vicerpf`, `bcpack-rs`, `silicon-rans` e fonte Kaushan Script) e **Vice Mapa** (`andsouzam/vice-mapa`, CC BY 4.0 / MIT).
- **Runtimes Externos:** Microsoft DirectX 12 Agility SDK, SDL3 (`libsdl-org`), NVIDIA DLSS / Streamline, AMD FidelityFX FSR, Intel XeSS.

Consulte o arquivo completo **[CREDITS.md](./CREDITS.md)** para links, hashes/commits exatos, atribuições detalhadas e avisos de licença (GPL-3.0 / MIT / CC BY 4.0 / zlib).

---

## Como Instalar / Atualizar

1. Baixe **`GTAVI-ClickAndPlay-Setup.exe`** da [última Release](https://github.com/andsouzam/gtavi-releases/releases/latest) e execute.
2. Abra o atalho **GTA VI** na Área de Trabalho (ou `GTAVI.exe`).
3. Nas próximas atualizações, o próprio `GTAVI.exe` avisa e aplica o pacote `GTAVI-Update.zip` automaticamente verificando o `SHA256SUMS.txt`.
