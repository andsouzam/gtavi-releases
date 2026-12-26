# GTAVI — AndCity Nativo (Releases)

Repositório oficial de distribuição de binários e atualizações do **GTAVI (AndCity Nativo)** em modo *Click-and-Play*.

> [!IMPORTANT]
> Este pacote contém apenas o executável launcher (`GTAVI.exe`), os binários nativos, mods integrados e runtimes gráficos necessários. **Nenhum arquivo original do jogo (~209 GB) está incluído.** Na primeira execução, basta apontar a pasta onde está `game_scarlett_master.exe`.

---

## Principais Recursos

- **`GTAVI.exe` Unificado + Auto-Update:** Ao iniciar, verifica rapidamente se há uma versão mais nova publicada aqui no GitHub (`SHA-256` verificado), permitindo atualizar preservando seus saves e configurações em `home\`.
- **Fluxo Integrado no Menu de Pausa:** `Menu AndCity`, `Mapa de Leonida` e `Conquistas` abrem diretamente sobre o Menu de Pausa e retornam à pausa ao fechar (`Esc` / `B`), além da opção nativa **Sair do jogo** na aba *Jogo*.
- **Mapa Interativo de Leonida:** Aba `Mapa` no menu `F1` e atalho no Menu de Pausa com **11.084 pontos de interesse**, **GPS ao vivo** e **teleporte**.
- **Mod Homestead v0.5.0 Nativo:** Compre casas, apartamentos, garagens, docas, oficinas e decore interiores (`H` a pé ou `L3 + R3` no controle).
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
