# Créditos, Projetos Base e Licenças — Grand Theft Auto VI (Click-and-Play)

O **Grand Theft Auto VI (GTAVI)** é construído em cima do **Darner** e suas atualizações como **base principal**, reunindo e adaptando recursos de diversos projetos abertos e mods criados pela comunidade.
- **Repositório de Código-Fonte (GPL-3.0-or-later):** [`https://github.com/andsouzam/andcity-source`](https://github.com/andsouzam/andcity-source) *(código completo usado nesta distribuição, incluindo engine adaptada e launcher/instalador Click-and-Play)*.
- **Repositório de Releases Binárias:** [`https://github.com/andsouzam/gtavi-releases`](https://github.com/andsouzam/gtavi-releases)

Todos os arquivos originais do jogo ficam fora destes repositórios; abaixo estão os créditos completos de cada projeto envolvido.

---

## 1. Base Principal & Compatibilidade Nativa

- **Darner** — *Base principal do projeto e suas atualizações*
  - Repositório: `https://git.gtahub.st/TrustNo1/Darner`
  - Licença: `GPL-3.0-or-later`
  - Responsável pela base completa do executável nativo, tradutor Direct3D 12 / HLSL, camada HLE, menu F1/F10, gerenciamento de perfis/saves/logs e atualizações contínuas usadas como núcleo desta distribuição (incluindo `bdba7f91` dobrando o pool de objetos posicionados `8k → 16k` em `object_room.rs` contra crashes em `+0x35ca2d2`, além de correções de contribuidores como **Coroq**, **Zenka**, **pixzl**, **VictorGabb** e **Badjo** listados em `NOTICE.md`).
- **Hustler** por **CoinTosser**
  - Repositório: `https://git.gtahub.st/skodar/CoinTosser`
  - Licença: `GPL-3.0-or-later`
  - Base para o executável nativo de Windows em `native/` e partes do compilador/otimizador de shaders.
- **larp** (CNF, commit `1c2a608`) & **LarpCity** (`https://github.com/larpcity/larp`, branch `main`, commit `0fb659f67`)
  - Licença: `GPL-3.0-or-later`
  - Projeto base original de compatibilidade, tradução de memória/heap, barreira D3D12 e subsistemas.
- **larp-more-better**
  - Licença: `GPL-3.0-or-later`
  - Referência de integração nativa para o botão **Sair do jogo** (`EXIT_GAME`) no Menu de Pausa e base de **Raw Reflections (Beer RR)** para Ray Reconstruction (por **Beer**).
- **tequila** (`https://github.com/recompdev/tequila`, v0.7.2 – v2.0.0, `GPL-3.0`)
  - Referências de endereçamento de amostragem, centralização exata de analógico (`tequila 0.3.0`), separação de recursos R11G11B10 (`49973e7`), detecção/importação de saves e conquistas (`v0.7.2`), e portas seletivas até `v1.1.0` (modo **RenoDX HDR**, **Far RT Reflections** `DARNER_RT_FAR_OBJECTS` opt-in para reduzir custo de CPU, **Steady Indirect Light** revisado com limpeza de rastros, preset opcional **Peacerabbit** de sombras solares/noturnas nítidas `DARNER_SHADOW_FIX`, transição suave de árvores `tree_fade` de 5 m para 10 m, ritmo `pace` no mapa/pausa, guarda de cache `D3DSCache`, prompts nativos de voo e controle ao vivo de câmera no mapa em `mapmark.rs`, áudio surround 5.1/7.1, gatilhos DualSense no zoom do mapa, correção do watchdog climático pós-cheat, cache de texturas ainda não alocadas, remoção dos cortes em heaps de textura, guarda de raw mouse com TrueKeys, e na **`v1.1.0`**: guarda de leitura nula em roda de veículo `wheelguard.rs` / `DARNER_WHEEL_GUARD`, limite de alcance de seleção em mira/luneta eliminando picos de frametime ao mirar `aim_selection.rs` / `DARNER_AIM_SELECTION`, ampliação das listas de liberação de GPU de 40.000 para 262.144 entradas `release_lists.rs` / `DARNER_RELEASE_LISTS`, fallback somente-leitura para `pipelines.bin` bloqueado por antivírus/backup `Compiled::open_to_read`, ring rotativo de 4 slots para cópias de profundidade/vetores no Frame Generation `generate.rs`, guarda de backoff ao desativar Sharper Textures em `texture_distance.rs`, escala de sensibilidade do mouse em lunetas pela tangente do FOV `scopelook.rs` / `DARNER_SCOPE_LOOK`, gatilhos literais com rótulos em pé no estande de tiro `HeldLayout::on_foot`, e precedência da linha `Screenshot` no `bindings.ini`).
  - Portes adicionais **`v2.0.0`**: escala de exposição automática do DLSS (`DLSS.Exposure.Scale = 0.25`, `recompdev#615`, preservando folhas finas e lâmpadas em fios) e correção de poses por subparte em portões/portas abertas eliminando cintilação de sombra RT (`Ememas07#168`, em `darner-ray-gather`).
- **Leonida Enhanced Edition** por **lowbit** (`https://github.com/lowbit/leonida-enhanced-edition`, `v3.4.0`)
  - Referência estética para os **18 Filtros de Cor** + **Intensidade** reimplementados de forma limpa em HLSL (`shaders/screen.hlsl` / `render/laid.rs`).
- **clancy-larp** por **ka1qux** (`https://github.com/ka1qux/clancy-larp`, v2.2.0 – v3.1.21, `GPL-3.0-or-later`), com patches de **mandy (`MandyFR`)** e **coroq**
  - Correções do executável 1.0.2.1 integradas ao `darner-pc` / `darner-loader`: limpeza do pool de quadros (`frame_pools.rs`), proteção contra limites/sentinelas de esqueleto e listas (`dead_ends.rs`: `DARNER_BROKEN_HALVES`, `DARNER_LIST_SEARCH`, `DARNER_END_STOP`), guardas anti-crash e de estabilidade (`pool_empty.rs`, `slot_pools.rs`, `vehicle_pool.rs`, `queue_put.rs`, `phase_room.rs`, além dos guardas da `v3.1.1`: `empty_pools.rs`, `missing_link.rs`, `page_guards.rs`, `no_pages.rs`, `light_slots.rs`, `world_check.rs`, leituras escalares alinhadas e fallback seguro no carregador), sincronização de ondas e espumas na água (`water_order.rs`), inicialização nativa do **VISE** script host (`mods/vise.rs`), **Reflexos em detalhes máximos (`FullReflections`)**, limite proporcional de cache DirectStorage (`room_for_textures`), resoluções adicionais `1600x900`/`3840x1080`, filtro temporal inicial de sombras RT e câmera submersa (`picture_fixes.rs`: `DARNER_FIRST_MOVE`, `DARNER_WATER_GLASS`), estabilização em dupla precisão do near-detail (`near_detail.rs`: `DARNER_STEADY_NEAR_DETAIL`), detecção de cortes de câmera e pausas para resets de Frame Generation (`DARNER_FG_HISTORY_BREAKS`), importação de saves/conquistas, e portes seletivos da **`v3.1.2` – `v3.1.16`**: `job_share` para paralelização de workers, espelho da arena de frames em VRAM sem Resizable BAR (`mirror.rs` / `filled.rs`) + correção `Mapped::made` em `render/{views,card}.rs` para inicialização sem Resizable BAR (`v3.1.13`), sombras tiled em `-Od` para RTX 50 (`616..620`), máscara de bias do DLSS para partículas/vidros (`dlss.rs`), tabela rápida de famílias DXGI (`decode.rs`), marcação por palavra em `pool.rs`, `DARNER_SKIP_SHADERS`, mitigação para placas de 8 GB VRAM e re-residência WDDM (`DARNER_CARD_RECLAIM`, pacing de snapshots/heaps, redução de bench RT e `NOT_SHORT`), supressão de atalhos de Teclas de Aderência/Alternância em janela ativa (`DARNER_STICKY_KEYS`), leitura segura de páginas `PAGE_NOACCESS` para mods (`program::can_be_read`), limite de threads após falhas de compilação de shaders (`compiling.txt`), caps de **25 / 50 FPS**, e na **`v3.1.16`**: 3 guardas contra crash de sujeira em veículos sem parte de itens (`title_faults.rs`), relógio real por quadro para ondas em água rasa `water_clock.rs` / `DARNER_WATER_CLOCK`, redução do limiar de residências de pipelines de 20 GiB para 14 GiB em PCs com 16 GB de RAM + override `DARNER_PC_RENDER_PIPELINES_KEPT`, parada segura de `Back::Moving` sob alívio de VRAM em `files_card.rs`, e monitor de avisos de gargalo em segundo plano `panels/warns.rs` (VRAM, RAM, CPU, GPU e espaço no disco de shaders, configurável por `perf_warnings` no F1).
  - Correções adicionais **`v3.1.20` – `v3.1.21`**: ampliação de `TASKS_PLACES` (`55k → 100k`) e `PIECES_PLACES` (`70k/104k → 200k`) em `engine/object_room.rs` evitando crashes em cenas densas, hash de contagem real de caixas AABB em `render/rays.rs::Inputs::sum`, e retry seguro de resize de swapchain em `render/screen.rs`.
- **xiaohu-launcher** (`https://github.com/larpxiaohu/xiaohu-launcher`, `v4.3.1` – `v4.3.2`)
  - Otimizações de CPU/GPU/VRAM e descanso temporal: `render/hollow.rs` (economia de ~127 MiB com RT off), `render/smoke_light.rs`, crate `darner-ray-gather` + `engine/ray_gather.rs` (coleta paralela de raios com thread auxiliar AVX2/FMA), `engine/cascade_rest.rs` (mantido desligado por padrão conforme **`v4.3.2`** para evitar carros piscando ao sol; opt-in `DARNER_PC_CASCADE_REST=1`) e `engine/mirror_rest.rs` + `render/mirror_rest.rs` (descanso temporal de reflexos opacos com shader de reprojeção `71883e40620a567a.rested*.dxil` e 3ª variante tabled da **`v4.3.2`**).
- **PengVIn** (`https://radicle.network/nodes/oak.radicle.garden/rad:z2K8fticzSEZb5PF9YDFk2GHY3V3b`, `GPL-3.0`)
  - Portes seletivos da arquitetura e otimizações de motor adaptados ao ambiente Windows + NVIDIA (build retail `1.0.2.1`): infraestrutura de patches reversíveis e stubs próximos (`near.rs` / `replace.rs` em `darner-loader`), prioridade **MMCSS (`Pro Audio`)** e respeito à topologia real de cache L3/núcleos (`system/{cores,threads,trim}` / `darner-sound`), ajustes de espera/submissão (`fence_polls`, `spin_fixes`, `tupdate`, `render::{objects,submit}`), 6 guardas/correções de estabilidade (`script_shutdown_gc`, `ccd_pair_lookup`, `secmo_colliders`, `task_delete_sync`, `world_clear_sync`, `leg_ik_bound`), aceleração em simulação/áudio/mapa/prefetch (`mixer`, `map_types`, `entity_rates`, `prefetch_l2`), deduplicação e controle de pipelines em 8 GB VRAM (`render/{files,files_card,pipelines}`), e módulos AVX2/FMA/lock-free de `engine::native_jobs` (`visibility`, `visible/*`, `simulation/*`, `prepare/*`, `batches`, `coronas`, `instance_indices`, `light_volumes`, `texture_table`, `waiters`, `ready_calls`, `body/*`, `decide/*`, `draws/{exact,order}`, `alone/*`, `chores/*`, `scene/*`, `single/*`, `sweeps::purge`).
- **DropItLikeItsHot** (`https://github.com/RicerBoy/DropItLikeItsHot`, `GPL-3.0-or-later`)
  - Passes extras de otimização e precisão (`fastfp`, `opt/more`, carregamentos vetoriais por `sozialamt`).
- **funk-larp** (`funkyraptorzz` / `GIMZZY`), **SAS CNF LARP LAUNCHER** (`SASKOMANDO` / `moistman7`), **VIctory** (`Marvisak` e variantes `VIctory-xmem`, `victory-8gb`, `VIctory-Hydra`, `ReVIctory`, `DexNom`, `VIctory-RTX`, `longroad`), **VIctory Bogdy**, **VI-Patch** (`ZiZc3`), **Whiskey** (`nerofrizzy`), **larp-amd** (`iceboerg00`), **VIda-LARP** (`Zelbrad`), **XCL** (`ivall/xcl`, `GPL-2.0-only` como referência comportamental).

---

## 2. Vídeo, Neural Rendering, Áudio & DualSense

- **Vodka** por **skuza** (`git.gtahub.st/skuza/vodka` / `github.com/skuza-oss/vodka`, `GPL-3.0-or-later`, builds até `<= 0.9.2`)
  - *Nota: utilizado apenas código auditado até a versão 0.9.2.*
  - Contribuições integradas: Frame Warp e ajustes Reflex, bridge HDR10 para DLSS 5 Neural Rendering (`GCSC666`), densidade de população e distância de desenho, shaders substitutos de sombras/nuvens/água (`Vodka` contributors), thread dedicada de áudio Opus/mouse raw input, compactação de texturas, guardas de script e suporte completo ao **DualSense** via USB/Bluetooth (**twinsticks**, **Chris346logo/dualsense-ps5-parity 1.3**, **Sdore/SAxense** `MPL-2.0`, **vingt-2/dualsense-companion** `MIT`, **VIscosity** por `FrancescoGelosoEterea` e `marquezini`).
- **vodka-fw** por **tomk134** (`https://github.com/tomk134/vodka-fw`, commits `0ede3b2` e `02792df`, `GPL-3.0-or-later`) & **reflex2-framewarp-reshade** por **chasmlol** (`https://github.com/chasmlol/reflex2-framewarp-reshade`, `MIT`)
  - Predição de câmera, margem espelhada e parâmetros de Frame Warp.

---

## 3. Controles, Interface, Trainer, Conquistas & Online

- **TrueKeys** por **FiveNine** (`https://github.com/FiveNine/truekeys`, v0.6.3+, `GPL-3.0-only`)
  - Mapeamento nativo de teclado e mouse, aceleração gradual (`GasRiseMs`), minijogos/armas, câmera de mouse e prompts dinâmicos na tela.
  - Recursos de terceiros incluídos via TrueKeys: ícones **Kenney** (`www.kenney.nl`, `CC0 1.0`) e glifos baseados em **DejaVu Sans Bold** (Bitstream Vera license).
- **Meritline** por **SumoNoir (`iamdopamine`)** (`https://github.com/iamdopamine/Meritline`, `v1.8.2`, `MIT`)
  - Sistema de Conquistas, clonagem/injeção de entradas no Menu de Pausa, layout do hub, controle de som de navegação, catálogo oficial de conquistas (`EN`), troféus, ícones de conquistas (`1.png`..`54.png`) e prompts de botões Xbox/PlayStation.
- **worldsmith by worldsmithh** (**WorldSmithTrainerVI**, `https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI`, `GPL-3.0-or-later`)
  - *Aviso de atribuição (GPL-3.0 seção 7(b)):* **"worldsmith by worldsmithh"** e os contribuidores do `WorldSmithTrainerVI` são os autores originais das opções do trainer, métodos, assinaturas e mapeamentos de funções de script (com hashes da lista pública de natives do projeto VISE para o build 1.0.2.1). A arte/banner original do projeto WorldSmith é creditada a **Cavs** (esta interface usa o visual próprio do **GTAVI**).
- **Menyoo DX12** por **joeplenty** (`https://github.com/joeplenty/menyoo-dx12`, v4.1.3 / v4.3.2, `MIT`)
  - Integração multiplayer zero-cheats (`menyoo-mp-proto` MYCP v3, `menyoo-relay` MYRL v1 e `coop-standalone` com compatibilidade entre jogadores GTAVI e Menyoo DX12 nos relays públicos) e catálogo de armas do trainer.
- **ImpulseTriggersVI** por **okone1995** (`https://github.com/okone1995/ImpulseTriggersVI`, v0.2.0, `GPL-3.0-or-later`), com contribuições/referências de **DriveLab** (`MIT`) e **gta6master** (`MIT`)
  - Feedback nos gatilhos de impulso do controle Xbox conforme tração e deslizamento das rodas.

---

## 4. Mods & Ferramentas Integradas no Pacote

- **Homestead (v0.6.2)** por **seven** (`https://git.gtahub.st/seven/homestead`)
  - Mod para comprar propriedades, casas, apartamentos, garagens, oficina, docas e pets, integrado nativamente em `mods/Homestead/`.
  - Créditos internos do Homestead:
    - **mod-sdk** por **jack**
    - **Home-Sweet-Home** (conceito e inspiração)
    - **Kerosene** por **ACDevkit**
    - **vicehook** por **0x000NULL**
    - **vicerpf** (ferramentas RPF)
    - **bcpack-rs** & **silicon-rans** (texturas BC7/compression)
    - **Kaushan Script** font (`SIL Open Font License`)
- **Vice Mapa** (`https://github.com/andsouzam/vice-mapa`)
  - Dados e tiles do mapa interativo de Leonida com 11.084 locais, adaptado para o mapa nativo (`F1 > Mapa` e `Pausa > Mapa de Leonida`) com GPS e teleporte em tempo real. Dados sob **CC BY 4.0** e código sob **MIT**.
- **Modo VRAM** por **OSPDavid** (`https://github.com/OSPDavid/modo-vram`, `MIT`)
  - Referência de suspensão e restauração da área de trabalho/shell nativo do Windows (`explorer.exe`, Iniciar, Pesquisa e Widgets) integrada como opção **Modo VRAM** na aba **Gráficos**, com restauração automática garantida pelo jogo e pelo supervisor ao desligar ou encerrar a execução.
- **VISE — VI Script Extender (`v1.3.0`)** por **letilav0 e contribuidores** (`https://github.com/letilav0/VISE`, `MIT`)
  - Runtime de scripts Luau (`vise_core.dll`, `ViceHook.dll`, `vise-luau.asi`, `vise-textures.asi`, `vise-vfs.asi` e módulos `scripts/lib/`) embutido em `mods\vise\` para habilitar os mods baseados em Luau/celular (carregado somente quando `Gráficos Avançados` está ativo).
- **KZIOX Real 3.4.2** *(uso autorizado pelo criador em projeto externo)* (`https://libertycity.net/files/gta-6/252065-kziox-real-3-0.html`)
  - Integração completa na aba **Sistema e Gráficos >> Gráficos > Gráficos Avançados** (`Desligado` por padrão / `Modo Lite` / `Texturas Avançadas`), unindo scripts Luau + app **KZIOX REAL** no celular via **VISE v1.2.5**, plugin **`kz-neural.asi`** (`native 1`, Smart FPS e correção de FG 3x+), download único sob demanda das **461 texturas `ambientCG`** em alta definição no modo **Texturas Avançadas**, melhorias visuais nativas no motor **GTAVI** e correção nativa de leitura em handle único (`File::some`) sem depender dos plugins externos `kz-texfix.asi` ou `kz-faces-off`.

---

## 5. Runtimes & SDKs Externos Redistribuíveis

Cada componente abaixo permanece sob a licença de seu respectivo fornecedor:
- **Microsoft DirectX 12 Agility SDK** (`D3D12Core.dll`, `d3d12SDKLayers.dll`)
- **SDL3** (`SDL3.dll`, build oficial `libsdl-org`, licença **zlib**)
- **NVIDIA DLSS / Ray Reconstruction / Streamline** (`nvngx_dlss*.dll`, `sl.*.dll`) & **MFG-Unlocker (`v1.8.2`)**
- **AMD FidelityFX Super Resolution (FSR 3.1 / FSR 4)** (`amd_fidelityfx_*.dll`)
- **Intel XeSS** (`libxess*.dll`, `libxell*.dll`, `libxess_fg.dll`)

> Para a lista histórica completa de contribuidores individuais de C/Rust/HLSL e debugging RDNA/Proton herdada da base Darner, consulte `NOTICE.md` no código-fonte.
