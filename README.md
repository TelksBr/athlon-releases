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
  <img src="https://img.shields.io/badge/Plataforma-Android%208%2B%20%7C%20H1%20(ESP32%20%2B%20ATtiny816)-0F172A?style=for-the-badge" alt="Plataforma" />
</p>

Repositório público oficial de distribuição de binários (**OTA**) para o ecossistema **AthlonPro H1** e o aplicativo **Athlon Tuner Pro**.

> [!IMPORTANT]
> Este repositório contém **apenas binários de release e checksums SHA-256** consumidos diretamente pelo atualizador integrado do **Athlon Tuner Pro**. Para baixar manualmente a versão mais recente, acesse a aba **[Releases](https://github.com/TelksBr/athlon-releases/releases/latest)**.

---

## 📦 Artefatos publicados em cada release

| Arquivo | Descrição | Uso |
| :--- | :--- | :--- |
| `athlon-tuner-pro_vX.Y.Z.apk` | Aplicativo Android Release (R8 otimizado, Android 8.0+) | Instalação direta no celular ou atualização in-app |
| `athlon-tuner-pro_vX.Y.Z.apk.sha256` | Checksum SHA-256 do APK | Validação de integridade do instalador |
| `athlon-pro_h1_vX.Y.Z.bin` | Firmware **AthlonPro H1** (ESP32 + imagem **ATtiny816** embutida) | Atualização OTA via Wi-Fi direto pelo app |
| `athlon-pro_h1_vX.Y.Z.bin.sha256` | Checksum SHA-256 do firmware | Validação antes do envio à ECU |

> Nem todo release inclui novo firmware — quando uma atualização traz melhorias apenas no aplicativo Android, somente o `.apk` e seu `.sha256` são publicados. O seletor de versões do app busca automaticamente a versão mais recente de cada componente.

---

## 🚀 Principais recursos do ecossistema

### Firmware **AthlonPro H1** (ESP32 + ATtiny816)
- **Aquisição de TPS 14 bits (`ACC16`) não bloqueante** no ATtiny816 com preservação da resolução via UPDI e caminho duplo no ESP32: leitura instantânea (`0 ms` de atraso) para enriquecimento rápido (`dTPS/dt`) e leitura estabilizada adaptativa para mapas, lenta, DFCO, Pops e telemetria.
- **Mapas HD com interpolação bilinear** para injeção, ignição HD (`12×N` / até `16` linhas de TPS), eixos customizáveis e malha fechada Wideband/Narrowband com tabela alvo HD e aprendizado persistente em NVS.
- **Estratégias avançadas Pro:** Accel Pro (TPS/MAP/Híbrido), ASE Pro pós-partida, MAP Pro (`720°` por ciclo / EMA), Dwell Avançado por modelo físico RL da bobina, Lenta Two Step Pro e **Pops & Bangs por RPM** (curvas dedicadas de ignição, injeção e IACV).
- **Datalogger interno em Flash (`LOG3`)**: compactação 100% lossless com suporte a até **16 sessões dinâmicas** e taxas configuráveis (`10 / 5 / 2 Hz`).
- **Segurança & confiabilidade:** blindagem de bobina, bico e bomba de combustível, watchdog de hardware/UPDI, antifurto com trava persistente em NVS, exclusividade das entradas físicas `E25`/`E29` e scanner de I/O ao vivo.

### Aplicativo **Athlon Tuner Pro** (Android)
- **Telemetria BLE em tempo real** com painel completo, alertas e osciloscópio ao vivo.
- **Editor 2D e 3D de mapas e curvas** com **rastro ao vivo** nas células percorridas pelo motor.
- **Monitor de Ruído & Filtro do TPS** com osciloscópio comparativo (bruto vs filtrado), escala `Zoom Auto / 0–100%` e ajuste do filtro direto na RAM da ECU sem pausar a telemetria.
- **Leitor completo de datalogs internos** da ECU com gráficos, cursor detalhado e exportação CSV.
- **Saúde do Módulo & Diagnóstico:** monitoramento de link UPDI, versão do ESP32, versão registrada vs embutida do ATtiny816, fuses de hardware e histórico de falhas.
- **Atualizador OTA integrado** com seletor de versões disponíveis/baixadas para app e firmware.
- **Simulador H1 nativo** embutido para testar mapas e estratégias offline antes de subir na moto.

---

## 📲 Como instalar e atualizar

### 1. Instalar ou atualizar o App Android
1. Baixe o arquivo `athlon-tuner-pro_vX.Y.Z.apk` no **[último release](https://github.com/TelksBr/athlon-releases/releases/latest)** (ou atualize diretamente pela tela **Atualizações** dentro do próprio app).
2. Instale o APK no Android (habilite *Instalar apps desconhecidos* se solicitado).
3. As atualizações preservam seus mapas salvos e logs locais.

### 2. Atualizar o Firmware H1 via OTA (recomendado)
1. Com a **chave ligada e o motor desligado**, conecte o **Athlon Tuner Pro** à ECU via Bluetooth.
2. Acesse **Sistema → Atualizações**, selecione a versão desejada do firmware `AthlonPro-H1` e baixe o binário.
3. Siga o assistente de envio OTA via Wi-Fi da ECU até a conclusão e reinicialização do módulo.
4. Após reiniciar, **mantenha a chave ligada com o motor parado por ~3 segundos**: se houver atualização embutida do **ATtiny816**, o ESP32 grava e valida automaticamente o co-processador via UPDI.
5. Confirme em **Sistema → Saúde → Módulo** que *Versão registrada do ATtiny* e *Versão incluída no firmware* coincidem.

---

## 🔐 Verificação de integridade (`SHA-256`)

Todos os binários acompanham um arquivo `.sha256`. Para conferir manualmente antes de instalar:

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

## ⚠️ Compatibilidade e avisos de segurança

> [!CAUTION]
> - Os firmwares `athlon-pro_h1_*.bin` são destinados **exclusivamente ao hardware Athlon H1 (M250X)**. Não tente gravar em outros modelos de ECU.
> - **Nunca atualize o firmware com o motor em funcionamento** nem com bateria fraca/instável (`< 11,5 V`).
> - Sempre faça backup do seu mapa `.mm` antes de atualizações maiores e confira a calibração de **TPS, roda fônica, bobina (Dwell) e sonda** antes da primeira partida após uma troca de mapa.
> - Ajustes de injeção e ponto de ignição afetam diretamente a integridade mecânica do motor; realize validações progressivas com leitura de sonda confiável.

---

## 🔗 Links úteis

- **Última versão:** [Releases · Latest](https://github.com/TelksBr/athlon-releases/releases/latest)
- **Histórico completo:** [Todas as versões](https://github.com/TelksBr/athlon-releases/releases)
- **Editor Web (Athlon Lab Pro):** [athlon-lab.sshtproject.com](https://athlon-lab.sshtproject.com)
