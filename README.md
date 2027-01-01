# Grand Theft Auto VI — Edição Nativa (Click-and-Play)

Distribuição oficial **Click-and-Play** do **Grand Theft Auto VI** nativo no PC com foco em desempenho, qualidade visual, controles nativos e sistemas integrados ao jogo.

> [!IMPORTANT]
> Este pacote inclui apenas o launcher (`GTAVI.exe`), os binários nativos, mods integrados e runtimes gráficos. **Os arquivos originais do jogo (~209 GB) não estão incluídos** — basta colocar a pasta `game` dentro da pasta `Grand Theft Auto VI` (ou selecionar o local onde está `game_scarlett_master.exe` na primeira inicialização).

> [!WARNING]
> **Foco exclusivo em GPUs NVIDIA:** O projeto é desenvolvido e otimizado com foco total em placas de vídeo **NVIDIA** (DLSS, DLSS 5 Neural Rendering, Frame Generation, Ray Reconstruction e Reflex / Frame Warp). **Não portamos melhorias específicas nem oferecemos garantias de funcionamento ou suporte para placas AMD.**

---

## Por que usar o GTAVI Nativo?

- **Abrir e Jogar (`GTAVI.exe` Único, Tela Cheia e Joystick):** Sem scripts `.cmd` nem janela de console. Toda a experiência do **Grand Theft Auto VI** (perguntas de atualização, barra de download/instalação, avisos, **Menu Inicial**, **Preparação de Shaders** contínua sem piscar e sem moldura, **Sistema e Gráficos** e **Atlas de Leonida**) roda em **tela cheia** sobre **21 artes em alta definição de GTA VI**, **100% operável pelo joystick**, teclado e mouse (mantendo apenas o `setup.exe` tradicional para instalação inicial).
- **Mais Desempenho e Qualidade Visual no PC:** Compilado com otimizações `x86-64-v3` (AVX2/FMA/BMI2), caminhos AVX2/FMA em **visibilidade, simulação, ossos/poses, seleção de esferas e ordenação radix de draws (`engine::native_jobs`)**, escalonamento MMCSS e topologia L3 otimizados para Windows, **deduplicação de texturas em 8 GB VRAM**, correções nativas para **chuva e clima dinâmico** no mundo livre, **complementos extras do jogo (Edição Ultimate e Pacote Vintage) habilitados por padrão** e todos os runtimes gráficos já embutidos — sem avisos pedindo downloads extras ao iniciar.
- **Sistemas Integrados ao Visual do Jogo:** Tela inicial própria com perfis protegidos, painel **Sistema e Gráficos** em tela cheia no estilo nativo, **Atlas Interativo de Leonida**, sistema de **Conquistas**, mod **Homestead**, **Online Cooperativo** e **Trainer** completo em Português (`pt-BR`).

---

## Visual & Telas Nativas (`Menu Inicial` e `Sistema e Gráficos`)

| Primeiro Uso — Criação de Perfil | Tela Inicial — Perfis & Acesso Rápido |
| :---: | :---: |
| ![Criação de Perfil no Primeiro Uso](./docs/images/menu-inicial-primeiro-uso.png) | ![Tela Inicial com Perfis e Continuar](./docs/images/menu-inicial-principal.png) |

| Sistema e Gráficos — Aba `Tela` | Sistema e Gráficos — Aba `Gráficos` (`Modo VRAM` & Presets) |
| :---: | :---: |
| ![Sistema e Gráficos — Aba Tela](./docs/images/opcoes-tela.png) | ![Sistema e Gráficos — Aba Gráficos](./docs/images/opcoes-graficos.png) |

---

## Recursos Gráficos & Performance

- **Presets Unificados (*Console / Qualidade*) + Resolução Livre:** Alterne em segundos entre **Xbox Series S**, **Xbox Series X**, **PlayStation 5**, **PlayStation 5 Pro**, perfis PC (*Ultra desempenho* a *Máx.*) ou *Personalizada* mantendo sua **resolução, proporção de tela (incluindo `3:2`, `16:10`, `21:9`, `32:9`, `4:3`), seletor de monitor** e **modo de janela totalmente livres** — além de controle para a **tecla F7**, ocultação do **aviso de shaders em jogo**, posicionamento/escala de HUD e controle de barras em cutscenes e pausa.
- **Modo VRAM (em *Gráficos*):** Opção **Ligado / Desligado** em **Sistema e Gráficos > Gráficos** (e `F1`) que encerra processos nativos da área de trabalho do Windows (`explorer.exe`, Iniciar, Pesquisa e Widgets) enquanto você joga para liberar VRAM extra em placas de **8 GB**, restaurando o `explorer.exe` automaticamente ao desligar a opção, sair do jogo ou encerrar inesperadamente.
- **Upscaling Completo + DLSS 5 Neural Rendering:** Suporte nativo a **NVIDIA DLSS**, **AMD FSR 3.1 / FSR 4** e **Intel XeSS**, além do **DLSS 5 Neural Rendering (DLSSNR5)** habilitado também para placas RTX compatíveis fora da série RTX 50 — agora com ajuste de **estilo**, número de **passagens (1 a 10)** e escala granular de renderização (**15%, 25%, 35%, 50%, 75% e 100%**) diretamente em **Sistema e Gráficos**. As opções de **HDR** aparecem automaticamente apenas quando o HDR está disponível na sua tela.
- **Geração de Quadros Múltipla (2x / 3x / 4x):** Escolha entre **DLSS Frame Generation**, **AMD FSR FG** ou **Intel XeSS Frame Generation**, com **MFG-Unlocker v1.8.2** integrado para liberar geração múltipla de quadros também em GPUs RTX 20/30/40.
- **Ray Tracing, Beer RR & Baixa Latência:** Suporte completo a **Ray Tracing**, **Reflexos em detalhes máximos (`Full Reflections`)**, **Reflexos RT distantes** opcionais (`opt-in` para preservar CPU), **Ray Reconstruction** (com **Reflexos brutos / Beer RR**), **NVIDIA Reflex + NVIDIA Frame Warp** e **V-Sync** configurável.
- **Gráficos Avançados (KZIOX Real 3.4.2 + VISE v1.2.5 — em *Gráficos*, padrão `Desligado`):** Integração completa com o **VISE v1.2.5** embutido (`mods\vise`, carregado somente quando ativado) e três modos — **Desligado** (padrão de fábrica), **Modo Lite** (iluminação dinâmica KZIOX Real 3.4.2 + `kz-neural.asi` com Smart FPS e modo nativo para todo o ciclo de dia/chuva/noite, água, câmera corporal e **app KZIOX REAL no celular**, além das melhorias nativas de reflexo, água, névoa e nitidez; `Shift+K` abre o painel sem o celular e `Shift+O` alterna on/off) e **Texturas Avançadas** (baixa automaticamente uma única vez o pacote com **461 texturas `ambientCG`** em alta definição via `GTAVI.exe`).
- **Sistema e Gráficos (Tela Cheia), Política de Atualizações, Confirmação de Reinício, Repreparar Shaders & Overlay (`F1` / `F10`):** Enquanto o painel **Sistema e Gráficos** em tela cheia organiza cada categoria em grupos claros (*Tela* em Saída/Latência/HDR/Imagem; *Gráficos* com seção dedicada **DLSS 5** e **`Gráficos Avançados`**; subpágina **Gráficos >> Avançados** com distâncias de objetos/LOD, tesselação/geometria/renderização e qualidade/simulação/ondas/reflexos da água; *Controles*, *Online*, *Saves*, *Jogo* com **`Atualizações ao iniciar`** (`Perguntar antes de atualizar`, `Atualizar automaticamente` ou `Ignorar atualizações`), chave **Mostrar aba Trainer** mantendo o Trainer oculto por padrão, **`Reiniciar e Repreparar Shaders`** para reconstruir todos os shaders/pipelines em tela cheia caso necessário — além do argumento **`GTAVI.exe --limpar`** para limpar todo o cache/shaders antes de abrir — e **`Voltar para a tela de início`** para retornar sem sair do aplicativo) e confirma opções que exigem reinício recarregando o último save automaticamente, o menu em sobreposição mantém todos os controles granulares e estatísticas (`F3`) acessíveis a qualquer instante.

---

## Mecânicas & Recursos Integrados

- **Tela Inicial Nativa & Perfis com Avatar, Senha e Importação Direta:**
  - Criação guiada do perfil no primeiro acesso (nome + **avatar dos personagens de GTA VI** ou foto própria) **com importação de save integrada diretamente na criação** (detecção automática ou seleção de pasta no PC).
  - Exibição automática de **Continuar** quando já existe save no perfil selecionado.
  - Criação rápida de novos perfis (`N` no teclado / `X` no Xbox / `□` no PlayStation), troca entre perfis com as setas e editor completo (`E` / `Y` / `△`) para renomear, trocar avatar, definir **senha individual**, ativar **proteção contra exclusão** ou remover perfis.
- **Menu de Pausa Expandido, Perfil Ativo & Saída Segura:**
  - Indicador visual do **perfil ativo** (avatar e nome) exibido no topo do **Menu de Pausa** e em **Sistema e Gráficos**, além de troca rápida de perfil **sem reiniciar o processo** quando ainda nos menus iniciais.
  - Acesso direto no Menu de Pausa ao **`Sistema e Gráficos`** (Tela Cheia), **`Mapa de Leonida`** (Tela Cheia), **`Conquistas`** e **`Homestead`**, retornando à pausa ao fechar (`Esc` / `B`), além da opção **`Voltar para a tela de início`** (para trocar perfil ou reconfigurar opções sem fechar o jogo) e **`Salvar e fechar o jogo`** na aba *Jogo*.
- **Atlas Interativo de Leonida (Tela Cheia & `F1 > Mapa`):**
  - Mapa completo em alta resolução (Dia e Noite) com mais de **11.000 pontos de interesse** agrupados por contagem no zoom distante, exibição inteligente por proximidade no zoom próximo para navegação fluida, busca instantânea, filtros por categoria, câmera livre ao vivo com botão direito/analógico, **GPS em tempo real** e **teleporte direto** para qualquer local (duplo clique no mapa ou navegação completa no controle: analógicos movem/cursor, `LT`/`RT` zoom, `LB`/`RB` categorias e setas no HUD).
- **Homestead v0.5.8 Nativo:**
  - Compre casas, apartamentos, garagens, docas e oficinas, personalize interiores e gerencie propriedades abrindo pelo **Menu de Pausa > Homestead**, botão rápido em `F1` (`View + Menu`), tecla `H` a pé ou segurando `View` no controle (com correção nativa do `Mapa` no menu de pausa e armazenamento de imóveis junto aos saves do perfil).
- **Importação de Saves & Conquistas (`Meritline v1.8.2`):**
  - Tela nativa de **Conquistas** com catálogo oficial em inglês/PT-BR, som de navegação configurável, suporte ao áudio/prompts completos e reconhecimento de conquistas a partir de saves pré-existentes.
  - Importe saves e progresso de instalações anteriores de **Clancy (`clancy-larp v3.1.13`)**, **Tequila (`v1.0.0`)**, **VODKA** (`<= 0.9.2`), **larp-more-better** ou pacotes locais `.zip` durante o **Instalador**, diretamente na **Criação de Perfil**, em **`Sistema e Gráficos > Saves > Importar save…`** (pela Tela Inicial aplica na hora sem reiniciar o executável) ou pelo overlay em **`F1 / F10 > Saves > Importar save…`**, além de exportação em `.zip` para backup.
- **Modo Online Cooperativo & Trainer (Opcional) em Português:**
  - Salas cooperativas compatíveis com **Menyoo DX12** nos relays públicos ou Direct P2P (com failover multi-região, barra discreta de sessão no topo, **Reconexão com 1 clique** após quedas e proteção de teleporte na bolha de streaming) e **Trainer** traduzido para **PT-BR** (oculto por padrão, podendo ser ativado a qualquer momento em **`Sistema e Gráficos > Jogo > Mostrar aba Trainer`**).
- **Controles PC Nativos, 1ª Pessoa & Haptics:**
  - Mouse e teclado nativos (**TrueKeys**) com **aceleração gradual no teclado (`GasRiseMs`)**, modo **Auto sem mouse** para ícones na tela, câmera livre/1ª pessoa com FOV independente a pé e em veículos, ícones dinâmicos Xbox/PlayStation/Switch Pro, **gatilhos adaptativos, limitador de velocidade no R2 e feedback háptico do DualSense** e **Impulse Triggers** no Xbox.

---

## Controles & Atalhos Rápidos

| Ação | Teclado / Mouse | Controle (Xbox / PlayStation) |
| :--- | :--- | :--- |
| Abrir Overlay Avançado GTAVI | `F1` ou `F10` | `View + Menu` / Menu de Pausa |
| Sistema e Gráficos em Tela Cheia | `Menu de Pausa > Sistema e Gráficos` ou `Tela Inicial > Opções` | Mesmo caminho |
| Mapa de Leonida em Tela Cheia | `Menu de Pausa > Mapa de Leonida` | Mesmo caminho (`Analógicos` / `LT`/`RT` / `LB`/`RB`) |
| Homestead (Imóveis & Decoração) | `H` (a pé) ou `Menu de Pausa > Homestead` | Segurar `View` (Touchpad no PS) ou `Menu de Pausa > Homestead` |
| Estatísticas de Desempenho | `F3` | Configurável em `Controles` |
| Novo / Editar Perfil (Tela Inicial) | `N` (Novo) / `E` (Editar) | `X`/`□` (Novo) / `Y`/`△` (Editar) |
| Importar Save | Instalador ou `Sistema e Gráficos > Saves > Importar save…` | Mesmo caminho (`F1 > Saves > Importar save…`) |

---

## Como Instalar e Atualizar

1. Baixe **`GTAVI-ClickAndPlay-Setup.exe`** na página de **[Releases](https://github.com/andsouzam/gtavi-releases/releases/latest)** e execute o instalador.
2. Aponte sua pasta `game` (onde está `game_scarlett_master.exe`) ou deixe-a dentro da pasta de instalação (`Grand Theft Auto VI\game`).
3. Abra pelo atalho **GTA VI** na Área de Trabalho (ou diretamente em `GTAVI.exe`).
4. Sempre que houver uma nova versão publicada aqui, o próprio launcher oferece a atualização automática preservando todos os seus perfis e saves (e migrando automaticamente instalações antigas em `AndCity` para `Grand Theft Auto VI`).

### Requisitos Mínimos

- **SO:** Windows 10 / 11 (64 bits)
- **CPU:** Processador com suporte a **x86-64-v3 / AVX2** (Intel Core 4ª geração+ ou AMD Ryzen 1000+)
- **GPU:** Placa de vídeo compatível com **DirectX 12** (NVIDIA RTX recomendada para DLSS, DLSSNR5, Frame Warp e Frame Generation; também suporta FSR e XeSS)
- **Arquivos Base:** Pasta original do jogo contendo `game_scarlett_master.exe`

---

## Créditos & Código-Fonte

- **Código-Fonte Público (GPL-3.0-or-later):** [`andsouzam/andcity-source`](https://github.com/andsouzam/andcity-source) *(engine `Darner` adaptada + código completo do launcher `GTAVI.exe`, instalador e atualizador)*.
- **Projeto Base Principal:** **[Darner](https://git.gtahub.st/TrustNo1/Darner)** (`TrustNo1` `v2026.12.30.01`, GPL-3.0-or-later) somado a contribuições essenciais da comunidade: **Hustler**, **PengVIn** (`rad:z2K8fticzSEZb5PF9YDFk2GHY3V3b`), **clancy-larp** (`ka1qux` `v3.1.13`, **mandy**, **coroq**), **tequila** (`v1.0.0`), **LarpCity**, **larp**, **larp-more-better**, **TrueKeys**, **Meritline (`v1.8.2`)**, **WorldSmithTrainerVI**, **Menyoo DX12**, **Vodka** (`<= 0.9.2`), **vodka-fw**, **reflex2-framewarp-reshade**, **dualsense-ps5-parity**, **SAxense**, **ImpulseTriggersVI**, **Homestead (`v0.5.8`)**, **VISE (`letilav0/VISE` v1.2.5, MIT)**, **MFG-Unlocker (`v1.8.2`)**, **Vice Mapa**, **Modo VRAM (`OSPDavid/modo-vram`, MIT)**, **KZIOX Real 3.2** *(autorizado pelo criador)* e runtimes gráficos (D3D12 Agility SDK, SDL3, NVIDIA DLSS/Streamline, AMD FSR e Intel XeSS).

Consulte **[CREDITS.md](./CREDITS.md)** para todas as atribuições, links, hashes e licenças completas.
