# GTAVI — AndCity (Releases)

Repositório oficial de distribuição de binários e atualizações do **GTAVI (AndCity)** em modo *Click-and-Play*.

> [!IMPORTANT]
> Este pacote contém apenas o executável launcher (`GTAVI.exe`), os binários nativos, mods integrados e runtimes gráficos necessários. **Nenhum arquivo original do jogo (~209 GB) está incluído.** Basta colocar a pasta `game` dentro de `AndCity` (`C:\Games\AndCity\game`) ou apontar onde está `game_scarlett_master.exe` na primeira inicialização.

---

## Principais Recursos

- **`GTAVI.exe` Unificado + Auto-Update:** Ponto único de entrada (sem precisar de `.cmd` externos). Detecta automaticamente `AndCity\game` (ou `AndCity\game\scarlet`), prepara configurações, VC++ Runtime, primeira inicialização nativa e verifica atualizações no GitHub (`SHA-256` verificado), preservando `home\` e saves intactos.
- **Chuva e Clima Dinâmico Ativados por Padrão:** Correções de chuva caindo no modo livre (`rain.rs` / `weather = rain`), alcance de neblina (`rain_range`) e progressão sazonal dinâmica (`weather.rs`) ligadas nativamente para todos.
- **Fluxo Integrado no Menu de Pausa:** `Menu AndCity`, `Mapa de Leonida` e `Conquistas` abrem diretamente sobre o Menu de Pausa e retornam à pausa ao fechar (`Esc` / `B`), além da opção nativa **Sair do jogo** na aba *Jogo*.
- **Mapa Interativo de Leonida (Tela Cheia + Sobreposição):** Pelo **Menu de Pausa > Mapa de Leonida**, abre o Atlas completo em **Tela Cheia** (igual a Conquistas) mostrando o mapa real Dia/Noite, regiões (`Vice City`, `Port Gellhorn`, `Lake Leonida`, etc.), busca (`/`), categorias, **11.084 locais**, GPS ao vivo e teleporte direto; pela aba **`F1 > Mapa`**, mantém a sobreposição transparente sobre o jogo (com opção *Tela cheia* para expandir).
- **Mod Homestead v0.5.0 Nativo:** Compre casas, apartamentos, garagens, docas, oficinas e decore interiores (`H` a pé ou `L3 + R3` no controle).
- **Otimizado (`x86-64-v3`):** Compilado com instruções AVX2/FMA/BMI2 para menor latência na tradução D3D12/shaders (compatível com AMD Ryzen 1000+ e Intel Core 4ª geração+).
- **Upscalers & Frame Generation:** Suporte a NVIDIA DLSS / Ray Reconstruction / Reflex / Frame Warp, AMD FSR 3.1 / FSR 4, Intel XeSS, V-Sync e Ultrawide.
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
