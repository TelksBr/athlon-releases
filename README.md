<p align="center">
  <img src="assets/banner.svg" alt="Athlon Tuner Pro — Public OTA Releases" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/TelksBr/athlon-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/TelksBr/athlon-releases?label=Último%20Release&color=38BDF8&style=for-the-badge" alt="Último Release" />
  </a>
  <a href="https://github.com/TelksBr/athlon-releases/releases">
    <img src="https://img.shields.io/github/downloads/TelksBr/athlon-releases/total?label=Downloads&color=F97316&style=for-the-badge" alt="Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Hardware-Athlon%20H1%20(M250X)-22C55E?style=for-the-badge" alt="Hardware H1" />
  <img src="https://img.shields.io/badge/Android-8.0%2B%20BLE-0F172A?style=for-the-badge" alt="Android 8.0+" />
</p>

<p align="center">
  <a href="#-o-que-é-o-athlonpro">Sobre o Projeto</a> •
  <a href="#-original-h1-vs-athlonpro-h1">Comparativo</a> •
  <a href="#-recursos-do-firmware-athlonpro-h1">Firmware H1</a> •
  <a href="#-recursos-do-app-athlon-tuner-pro">App Android</a> •
  <a href="#-guia-de-início-rápido">Como Instalar</a> •
  <a href="#-perguntas-frequentes-faq">FAQ</a>
</p>

---

## ⚡ O que é o AthlonPro?

O **AthlonPro** é uma evolução completa de firmware, aplicativo e ferramentas de calibração para a ECU programável **Athlon H1 (M250X)** — projetado do zero para entregar **precisão de injeção e ignição em nível profissional**, **diagnóstico transparente em tempo real** e **segurança embarcada rigorosa**, mantendo compatibilidade com o chicote, sensores e arquivos `.mm` da plataforma.

Este repositório (`athlon-releases`) é o **canal público oficial de distribuição OTA** do ecossistema:
- **Firmware `AthlonPro-H1`** (`.bin` contendo o binário do **ESP32** + imagem validada do co-processador **ATtiny816** embutida para atualização automática via UPDI).
- **Aplicativo Android `Athlon Tuner Pro`** (`.apk` compilado em modo Release R8, pronto para instalação e atualizações in-app).
- **Checksums `SHA-256`** individuais para cada artefato publicado.

<p align="center">
  <img src="assets/architecture.svg" alt="Arquitetura do Ecossistema AthlonPro H1" width="100%" />
</p>

> [!TIP]
> Quer baixar agora mesmo? Vá direto para o **[Último Release](https://github.com/TelksBr/athlon-releases/releases/latest)** ou navegue pelo **[histórico completo de versões](https://github.com/TelksBr/athlon-releases/releases)**.

---

## 🆚 Original H1 vs AthlonPro H1

| Recurso | H1 Original | **AthlonPro H1 + Tuner Pro** |
| :--- | :--- | :--- |
| **Interpolação dos mapas** | Degraus bruscos entre células | **Interpolação bilinear contínua** (transições suaves) |
| **Mapa de Ignição** | 2 curvas base interpoladas | **Mapa HD completo (`12×32` até `16` linhas de carga)** — TPS, MAP Aspirado ou Turbo |
| **Malha Fechada (Sonda)** | Alvo simplificado | **Tabela Alvo HD (`0,001 λ`)** + aprendizado HD persistente em NVS + Wideband/Narrowband |
| **Aquisição do TPS** | ADC 10 bits (~`0,12%`/passo) | **Oversampling 14 bits `ACC16` não bloqueante** (~`0,0076%`/passo) + caminho duplo (`0 ms` lag p/ `dTPS/dt`) |
| **Enriquecimento Rápido** | Clássico simples | **Accel Pro** (TPS, MAP ou Híbrido, decaimento configurável, desaceleração e Tip-In) |
| **Pós-Partida (ASE)** | Fixo básico | **ASE Pro** (máquina de estados por temperatura EOT com telemetria ao vivo) |
| **Leitura de MAP** | Média fixa | **MAP Pro (`720°` por ciclo 4T / Híbrido EMA)** + laboratório ao vivo no app |
| **Controle de Dwell** | Curva simples por bateria | **Dwell Avançado físico (RL)** por bateria, RPM, carga e temperatura |
| **Pops & Bangs** | Parâmetro global único | **Pops & Bangs Pro por RPM** (curvas dedicadas de Ignição, Injeção e IACV + integração inteligente com DFCO) |
| **Lenta & Largada** | Corte básico | **Lenta Two Step Pro** + Controle de Largada com rampa |
| **Datalog Interno (Flash)** | Até 2 sessões sem compactação | **Compactação `LOG3` 100% lossless (~6× mais tempo)** · até **16 sessões dinâmicas** (`10 / 5 / 2 Hz`) |
| **Telemetria & Editor** | Polling simples | **BLE Push 30 Hz**, tabelas 2D em 120 Hz com **rastro ao vivo**, gráficos 3D e **Simulador H1 nativo** |
| **Segurança & Diagnóstico** | Básico | **Antifurto com trava NVS**, blindagem de bomba/bobina/bico, fuses ATtiny816 e **Scanner de I/O ao vivo** |

---

## 🧠 Recursos do Firmware AthlonPro H1

### 1. Precisão de Sensores & Controle de Motor
- **TPS 14 bits (`ACC16`) não bloqueante no ATtiny816:** usa o acumulador de hardware do ADC (`16` amostras por varredura em `204,8 µs`) com preempção imediata (`0,1 µs`) caso um dente da roda fônica (CKP) precise do ADC — **zero latência adicionada ao sincronismo/ignição**.
- **TPS Dual-Path no ESP32:**
  - *Caminho rápido (`0 ms` de filtro no ESP32)* alimentando diretamente `dTPS/dt` (Enriquecimento Rápido clássico, Accel Pro e Tip-In).
  - *Caminho estabilizado* com filtro IIR adaptativo por rampa monotônica + trava Schmitt de repouso (`0,00%` limpo sem perder sensibilidade ao abrir o punho). Configurar filtro `0` desativa totalmente o filtro/trava para medição crua em bancada.
- **MAP Pro (`720°` / Híbrido):** integra a pressão do coletor sincronizada ao ciclo de 4 tempos, eliminando a pulsação típica de motores monocilíndricos em baixa/média rotação sem perder velocidade de resposta nas aceleradas.
- **Dwell Avançado (Modelo RL):** calcula o tempo exato de carga da bobina com base na indutância e resistência medidas, compensando variações de tensão da bateria, RPM e carga para máxima energia de centelha sem superaquecer a bobina.

### 2. Estratégias de Performance & Dirigibilidade
- **Accel Pro & ASE Pro:** controle dedicado de transientes (aceleração rápida por TPS, MAP ou Híbrido) e pós-partida térmica inteligente com bloqueio coordenado da malha fechada durante o aquecimento inicial.
- **Malha Fechada HD (`12×32`):** suporte completo a sonda **Wideband** (presets ODG/Nano/personalizada) e **Narrowband**, com zona morta PI, bloqueio em transientes, células de malha aberta e aplicação atômica do aprendizado diretamente no mapa.
- **Pops & Bangs Pro por RPM:** acionamento sempre ativo ou por botão (`E25`/`E29`), modo de lenta agressiva e **curvas individuais por RPM para Ignição, Injeção e IACV** sincronizadas com o RPM mínimo de Pops e o RPM máximo do mapa. O cut-off (DFCO) cede prioridade automaticamente quando o Pops é acionado.
- **Lenta Two Step Pro, Controle de Largada & Quickshifter:** corte ajustável, atraso de ponto, enriquecimento dedicado e controle fino de trocas rápidas.
- **IACV com repouso térmico:** desenergiza as bobinas do motor de passo após estabilizar a posição, reduzindo drasticamente o aquecimento da ECU e do atuador sem perder a contagem de passos.

### 3. Confiabilidade, Datalog & Proteções
- **Isolamento Dual-Core no ESP32:** Core 1 dedicado exclusivamente ao loop de motor/UPDI em tempo real; Core 0 dedicado a BLE, NVS e gravação de datalog.
- **Datalogger Interno `LOG3`:** gravação contínua na Flash interna da ECU com compactação **bit-exata (100% lossless)**, permitindo gravações muito mais longas (até **16 sessões** gerenciáveis dinamicamente), disparo automático ou manual e taxas de `10 Hz`, `5 Hz` ou `2 Hz`.
- **Proteções no ATtiny816:** Watchdog de hardware (`64 ms`), limite rígido de tempo de bobina (`PC0`) e bico (`PC2`), proteção contra perda de link UPDI (`350 ms`) e blindagem da bomba de combustível (`PC1`).
- **Antifurto robusto em NVS:** quando configurado para desarme por botão, após entrar em bloqueio só libera mediante autenticação no aplicativo.
- **Escrita transacional de mapas:** envio em lote com validação atômica e bloqueio de alterações de geometria de roda/fase enquanto o motor estiver girando.

---

## 📱 Recursos do App Athlon Tuner Pro

- **Painel em Tempo Real (30 Hz BLE Push):** RPM, TPS com 2 casas decimais (`0,00%`), MAP, Lambda/AFR, tempo de injeção, avanço de ponto, temperaturas (motor/ar), bateria, correção de malha fechada, status de saídas/entradas e osciloscópio ao vivo.
- **Editor de Mapas 2D e 3D Fluido:** tabelas otimizadas para telas de 120 Hz com **rastro ao vivo nas células percorridas** (com desvanecimento automático), seleção múltipla, soma, ajuste percentual, interpolação e histórico de Desfazer.
- **Monitor de Ruído & Filtro do TPS:** osciloscópio comparativo (sinal bruto vs filtrado), leitura separada de **ruído pico-a-pico** e **posição TPS (`%.2f%%`)**, modo **`Zoom Auto` / `0–100%`** e ajuste ao vivo do filtro gravando apenas `0x0914` na RAM da ECU sem pausar a telemetria.
- **Leitor Avançado de Logs:** baixe sessões gravadas na Flash da ECU ou grave pelo celular; inspecione todos os canais sincronizados em gráficos interativos e exporte para `.csv`.
- **Central de Saúde do Módulo:** verifique em segundos a versão do firmware ESP32, versão registrada vs embutida do ATtiny816, status dos **fuses do AVR (`OSCCFG`, `BODCFG`, `WDTCFG`)**, latência/gaps UPDI, horímetro, picos do motor e histórico de falhas.
- **Scanner de I/O ao Vivo:** mapeie entradas digitais e canais analógicos do chicote em tempo real com feedback instantâneo.
- **Simulador H1 Nativo (Offline):** roda o próprio núcleo C do firmware dentro do Android via JNI para testar mapas, cortes, malha fechada, Pops, Two-Step e logs sem precisar estar conectado na moto.
- **Atualizador OTA Integrado:** seletor organizado de versões disponíveis e baixadas (tanto para o App quanto para o Firmware H1).

---

## 🌐 Ecossistema Web — Athlon Lab Pro

Para edição em tela grande no computador, análise avançada de curvas, comparação de mapas `.mm`, auditoria de fase de injeção e acesso ao catálogo da comunidade:

👉 **[athlon-lab.sshtproject.com](https://athlon-lab.sshtproject.com)**

---

## 📦 O que há em cada Release

| Artefato | Finalidade |
| :--- | :--- |
| `athlon-tuner-pro_vX.Y.Z.apk` | Instalador Android oficial (Release R8, Android 8.0+) |
| `athlon-tuner-pro_vX.Y.Z.apk.sha256` | Hash SHA-256 para conferir integridade do APK |
| `athlon-pro_h1_vX.Y.Z.bin` | Firmware **AthlonPro H1** (ESP32 + ATtiny816 embutido) para OTA Wi-Fi |
| `athlon-pro_h1_vX.Y.Z.bin.sha256` | Hash SHA-256 para conferir integridade do firmware |

> **Nota sobre versionamento:** App e Firmware evoluem de forma independente. Releases focados apenas no aplicativo publicam somente o `.apk` + `.sha256`; releases com novidades na ECU publicam **Firmware + App** juntos. Dentro do app, a tela de **Atualizações** exibe automaticamente o último firmware e o último app compatíveis.

---

## 🛠️ Guia de Início Rápido

### Passo 1 — Instalar o Athlon Tuner Pro (Android)
1. Acesse o **[Último Release](https://github.com/TelksBr/athlon-releases/releases/latest)** pelo celular.
2. Baixe o arquivo `athlon-tuner-pro_vX.Y.Z.apk` e toque para instalar (autorize *Instalar apps desconhecidos* se o Android solicitar).
3. Abra o app: você já pode explorar o **Simulador H1** offline ou conectar direto à sua ECU via Bluetooth.

> Se você já usa o Athlon Tuner Pro, também pode atualizar direto pelo menu **Sistema → Atualizações** sem perder mapas salvos nem logs.

### Passo 2 — Fazer backup do seu mapa atual
Antes de qualquer atualização de firmware:
1. Conecte na ECU via BLE com a chave ligada e o motor desligado.
2. Em **Sistema → Arquivos**, exporte/salve uma cópia `.mm` do seu mapa atual no celular.

### Passo 3 — Atualizar o Firmware AthlonPro H1 via OTA
1. Garanta que o **motor está desligado** e a **bateria está saudável (`>= 12,0 V`)**.
2. No app, vá em **Sistema → Atualizações**, escolha a versão mais recente do firmware `AthlonPro-H1` e baixe o arquivo.
3. Inicie o assistente de atualização OTA (o módulo entra no modo Wi-Fi Updater e o app envia e valida a imagem automaticamente).
4. **Importante — Sincronização automática do ATtiny816:**
   - Após o ESP32 reiniciar com o novo firmware, **mantenha a chave ligada com o motor parado por ~3 segundos**.
   - Se o release incluir atualização do co-processador **ATtiny816**, o ESP32 grava e verifica automaticamente a Flash via UPDI.
5. Reconecte via BLE e confira em **Sistema → Saúde → Módulo**:
   - **Versão do Firmware ESP32** atualizada.
   - **Versão registrada do ATtiny** igual à **Versão incluída no firmware**.
   - **Gaps UPDI** em `0 ms` e **Resets silenciosos** em `0`.

### Passo 4 — Checklist rápido antes da primeira partida
- Confirme **Calibração do TPS (`0%` e `100%`)** em *Config → Sensores* (aproveite para testar no **Monitor de Ruído & Filtro do TPS**).
- Confirme **Roda Fônica / Sincronismo**, **Sonda (Wideband/Narrowband)** e **Bobina / Dwell**.
- Verifique se o **corte de giro**, **bomba de combustível** e **sensores de temperatura (motor e ar)** estão lendo valores coerentes antes de dar partida.

---

## 🔐 Verificação de Integridade (`SHA-256`)

Todos os arquivos publicados possuem checksum `.sha256`. Para validar manualmente:

**Windows (PowerShell):**
```powershell
Get-FileHash .\athlon-pro_h1_v1.3.59.bin -Algorithm SHA256
Get-Content .\athlon-pro_h1_v1.3.59.bin.sha256
```

**Linux / macOS:**
```bash
sha256sum -c athlon-pro_h1_v1.3.59.bin.sha256
sha256sum -c athlon-tuner-pro_v1.3.70.apk.sha256
```

---

## ❓ Perguntas Frequentes (FAQ)

<details>
<summary><strong>1. Em quais módulos o firmware AthlonPro H1 funciona?</strong></summary>

Exclusivamente em módulos **Athlon H1 (hardware M250X, arquitetura ESP32 + ATtiny816)**. Não tente gravar os arquivos `athlon-pro_h1_*.bin` em ECUs H2, H4 ou outros modelos de hardware.
</details>

<details>
<summary><strong>2. Perco meu mapa quando atualizo o firmware ou o app?</strong></summary>

Não — as atualizações preservam os mapas na NVS da ECU e os arquivos/logs locais no celular. Ainda assim, **sempre faça um backup `.mm`** antes de atualizar o firmware.
</details>

<details>
<summary><strong>3. Preciso gravar o ATtiny816 separadamente com gravador externo?</strong></summary>

Não! O firmware `athlon-pro_h1_*.bin` já traz a imagem validada do ATtiny816 embutida. No primeiro boot após o OTA, basta manter a chave ligada com o motor parado por alguns segundos que o ESP32 faz a gravação e verificação via UPDI automaticamente.
</details>

<details>
<summary><strong>4. Como validar na prática o ganho do TPS 14 bits (ACC16)?</strong></summary>

Com a chave ligada e o motor parado, abra **Config → Sensores → Monitor de Ruído & Filtro do TPS**, coloque o filtro em **Off (`0`)** e observe o **Ruído Bruto (p-p)** e a leitura **`TPS %.2f%%`**. Depois volte o filtro para **Leve (`150–200`)** e teste a abertura `0% → 100%` nos modos **`0–100%`** e **`Zoom Auto`**.
</details>

<details>
<summary><strong>5. Posso usar o app sem estar conectado na moto?</strong></summary>

Sim! O **Athlon Tuner Pro** possui modo **Mapa Offline** (para abrir e editar arquivos `.mm`) e o **Simulador H1 nativo**, que executa a lógica real do firmware no celular com cenários de Lenta, Carga, Desaceleração, Corte e acionamento dos botões `E25`/`E29`.
</details>

<details>
<summary><strong>6. Por que o Android pede permissão de Localização ou Dispositivos Próximos?</strong></summary>

O Android exige essas permissões de sistema exclusivamente para escanear e conectar via **Bluetooth Low Energy (BLE)** à ECU. O aplicativo não coleta nem envia dados de localização.
</details>

---

## ⚠️ Avisos Importantes de Segurança

> [!CAUTION]
> - **Nunca atualize o firmware com o motor funcionando** nem com bateria abaixo de `11,5 V`.
> - Alterações de combustível, ponto de ignição, dwell de bobina e corte de giro impactam diretamente a durabilidade e a segurança mecânica do motor. Realize ajustes de forma progressiva, sempre monitorando sonda (Lambda/AFR), temperatura e datalogs.
> - Este é um projeto independente de entusiastas/preparadores, fornecido *como está*, sem vínculo oficial com a fabricante do hardware original. A responsabilidade pelo uso, calibração e validação em dinamômetro ou pista é integralmente do usuário.

---

<p align="center">
  <strong>AthlonPro H1 &amp; Athlon Tuner Pro</strong><br/>
  <a href="https://github.com/TelksBr/athlon-releases/releases/latest">Último Release</a> ·
  <a href="https://github.com/TelksBr/athlon-releases/releases">Todas as Versões</a> ·
  <a href="https://athlon-lab.sshtproject.com">Athlon Lab Pro</a>
</p>
