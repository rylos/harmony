# Spec — Passaggio dell'Hub a Harmony-NG (Linux 6.18)

> Bozza 2026-12-18. Progetto: sostituire il firmware Logitech stock dell'Hub "Sala" con
> **Harmony-NG 4.x** (`iranl/harmony-ng`, licenza MIT, kernel Linux 6.18 + driver propri),
> salvando prima tutto e ricostruendo poi la configurazione sul nuovo sistema.
> Riferimenti Harmony-NG: `docs/FIRST_INSTALL_HUB.md`, `docs/OFFLINE_UNBRICK_AND_ROOT_GUIDE.md`,
> `docs/ROADMAP.md`, `docs/API.md`, `tools/migrate_hub_configs.py`.
> Cloni di studio: `/tmp/hng` (clone del 2026-12-18), note nostre in `firmware/work/iranl_harmony-ng.md`.
> Fork plugin: `/home/marco/dev/harmony-ng-plugins` (`rylos/harmony-ng-plugins`, branch `feat/onkyo-eiscp`, PR #49 su `Harmony-NG/harmony-ng-plugins`).

## 1. Stato attuale (verificato 2026-12-18, read-only)

| Voce | Valore |
|---|---|
| Hub | Pimento (skin 106, `0x6a`), fw **4.15.600**, **64 MB RAM**, 16 MB flash, IP `192.168.1.101`, remoteId `8084741` |
| Account/provisioning | accountId `3408688`, mode 3, `friendlyName` "Sala" (non serve per Harmony-NG) |
| Dispositivi | `79742668` TV Samsung QE75Q70A (IR+BT, transport 33), `43664638` NVIDIA Shield TV (BT, transport 32), `43664815` Onkyo TX-NR609 (IR), `33399168` Climatizzatore Samsung SH-12APG (IR), `80356608` TV Factory Menu Samsung UE50J6250 (IR) |
| Attività | `32923208` Guarda TV, `25582981` Shield, `51943837` Ascolta musica, `20513751` Condizionatore |
| Telecomandi | **1 touchscreen remoto** (mappe `16417…`: Device, Activity, Root + 7 protocolli IR). Modello esatto da confermare (Elite/Ultimate/950/Touch) |
| Integrazioni | Home Assistant `Remote.sala` (attività Shield, TV); Onkyo anche via integrazione `onkyo` e eISCP |
| App nostre | `harmony-remote` (core Rust + Android APK + desktop/CLI) via WS stock :8088; `~/dev/harmony` (`harmony.py`, ritirato per l'uso quotidiano) |
| Backup esistenti | `~/.config/harmony/backups/DeviceList-*.json` (parziale), `~/.config/harmony/hub.json` (cache config). **Nessun backup completo né raw** |

## 2. Decisioni da prendere prima di toccare l'Hub

| # | Decisione | Proposta |
|---|---|---|
| D1 | **Versione Harmony-NG** | **Deciso 2026-12-18:** si installa dal branch di default (`main`) del fork `rylos/harmony-ng` (`~/dev/harmony-ng`), allineato a `upstream/main` (`iranl/harmony-ng`) al momento dell'installazione: Marco vuole partecipare allo sviluppo. Leggere prima le issue aperte (#681 soft brick, #586 Wi-Fi 32 MB). |
| D2 | **Telecomando** | **Deciso 2026-12-18, rivisto lo stesso giorno:** il telecomando touchscreen (probabile Harmony Elite: ha i tasti Home Control) con il firmware stock **non funziona** con un Hub Harmony-NG: serve il rooting USB e `remote_ui` (`harmony-ng/docs/REMOTE.md`, tabella dei modelli). La Fase 4 è quindi **obbligatoria** e va fatta nella stessa finestra della Fase 2 (fino ad allora si comanda solo dalle app). Con il firmware NG lasciare spento "Physical Nav", altrimenti rocker e Home Control muovono lo schermo invece di arrivare all'Hub. |
| D3 | **App / HA** | **Deciso 2026-12-18:** backend Harmony-NG (:8089) in `harmony-core`, per app Linux (GUI/CLI) e APK; branch `feat/harmony-ng` di `harmony-remote`. HA: `ha-harmony-ng` o shim :8088 in transito. |
| D4 | **Backup** | **Deciso 2026-12-18:** `~/.local/state/harmony-ng/backups/` + copia su NAS `~/backup/harmony-ng/` (home Marco), con `MANIFEST.tsv` sha256. |

## 3. Fasi

### Fase 0 — Preparazione (nessun cambio sull'Hub)

- [ ] Identificare il modello esatto del telecomando (etichetta/EA: `16417` = touchscreen) e la versione batteria/firmware.
- [x] Macchina di installazione: pc-casa con **Python 3.13+** (verificato: 3.14.10), `ssh`/`scp`/`ssh-keygen`, `7z` (per le icone), `libfuse2` se si usa l'AppImage dell'installer.
- [x] Regola udev USB per l'Hub (`tools/udev/60-harmony.rules`: `046d:c129|c12b|c132` → `TAG+="uaccess"`): `sudo cp … /etc/udev/rules.d/60-harmony.rules && sudo udevadm control --reload`; ricablare.
- [x] Cavo micro-USB **dati** + alimentatore dell'Hub; power adapter originale (mai USB di monitor/PC portatile).
- [x] Scaricare release bundle Harmony-NG (`harmony-hub-v<ver>-linux-*.tar.gz`) o clonare `iranl/harmony-ng` in `~/dev/harmony-ng` (fuori dal repo `harmony`).
- [ ] Scrivere lo **storico config atteso** (device, attività, mappe, ingressi, tasti tenuti/lunghi) per il confronto post-migrazione.
- [ ] Gate: prerequisiti presenti, versione scelta, modello remoto noto.

### Fase 1 — Backup completo e verificato (Hub ancora stock)

> **Fatto 2026-12-18 (parte config):** `harmony backup` (harmony-remote, sola lettura) → `~/.local/state/harmony-ng/backups/stock-config-20261218-134321/` (sysinfo, discoveryinfo, provisioninfo, statedigest, config del motore, 11 risorse grezze + decodificate; `InstallerInfo` vuota sull'Hub), più `~/.config/harmony/` e i file di Home Assistant che citano Harmony (`.storage/core.*`: contengono token, permessi 600). Copia sul NAS verificata con `sha256sum -c`. Prova locale di `migrate_hub_configs.py`: 5 device, 4 attività, avvisi in `migrate-dryrun.log`. Restano i backup raw dopo il root (punto 3).

Tutto read-only fino a quando non parte il root tool (che fa da sé i backup raw).

1. **Risorse di configurazione via API** (script con WS :8088, come fatto per il censimento):
   - `proxy.resource?get` per `harmony://Account/3408688/{DeviceList,ActivityList,MapList,FunctionList,ProtocolList,AutomationConfig}` (e ogni altra risorsa in `/data/resources`, `AutomationConfig.json`, `Context.json`, ecc.).
   - Salvare il `resource` grezzo (stringa JSON) **e** la versione decodificata; salvare `etag`/`hetag`.
   - Salvare `setup.account?getProvisionInfo`, `connect.discoveryinfo?get`, `connect.sysinfo?get`.
2. **Backup nostri**: `harmony ir backup` (DeviceList), copia di `~/.config/harmony/` (`hub.json`, `onkyo.json`, `backups/`), export della config HA che usa `Remote.sala`, esportazione delle automazioni/scene che citano Harmony.
3. **Dopo il root** (Fase 2, prima di qualsiasi scrittura kernel/root):
   - `root_hub_usb.py` salva automaticamente l'archivio stock `/cache` + `/data` → `stock_hub_backup_<ts>.tar` (e `golden_hub_backup.tar` al primo run);
   - `install_kernel6.py` salva le immagini raw delle partizioni (`kernel.bin`, `kernel2.bin`, `root.bin`, `mfg.bin`, `data.bin`, `cache.bin`) in `backups/<hub>-<data>/`: **è il backup richiesto da `rollback_kernel6.py`**;
   - dump aggiuntivi consigliati via SSH: `/proc/mtd`, `/proc/cmdline`, `mtd:u-boot` (64 KiB), `mtd:mfg` (64 KiB), `/etc`, `/usr` (non inclusi nel tar `/cache`+`/data`).
4. **Verifica**: aprire i tar, calcolare sha256 di tutti gli archivi, salvare un `MANIFEST` con date/dimensioni/sha256; copia su NAS (`/volume1/...` o path backup) + locale; confrontare DeviceList/ActivityList/MapList con il censimento.
- [ ] Gate: due copie indipendenti (pc-casa + NAS) di config JSON + raw partitions, archivio verificato, rollback documentato (`rollback_kernel6.py`, `restore_stock.py`, guida `OFFLINE_UNBRICK_AND_ROOT_GUIDE.md`).

### Fase 2 — Installazione Harmony-NG sul Hub

1. **Root via USB** (l'Hub è già provisionato: il LAN root di Harmony-NG per l'Hub standard richiede un Hub non provisionato; il nostro ha XMPP, ma la via supportata è USB):
   ```bash
   python3 tools/install_hub.py --hub-ip 192.168.1.101
   # oppure a mano, in quest'ordine:
   python3 tools/root_hub_usb.py --hub-ip 192.168.1.101
   python3 tools/install_kernel6.py 192.168.1.101
   python3 build/deploy_hub.py 192.168.1.101
   ```
   Nota: il root Harmony-NG svuota la password di root e disattiva il watchdog stock (`/etc/nowatchdog`); crea/usa la chiave `~/.ssh/harmony_owner_ed25519`.
2. **Switch a Linux 6.18**: partizioni raw salvate, squashfs XZ + overlay JFFS2, merge `data`+`cache` (~10 MB), reboot. Verificare boot, SSH, web UI `http://192.168.1.101:8089`, log (`/api/logs`), Wi-Fi (se persa: Wi-Fi via USB con `tools/set_wifi_usb.py`).
3. **Migrazione automatica al primo deploy**: `deploy_hub.py` copia `/data/resources` e lancia `migrate_hub_configs.py`; prima di eseguirla, provare in locale sui file dumpati per leggere i **warning**:
   ```bash
   python3 tools/migrate_hub_configs.py --src stock/resources --dest migrated
   ```
   Aree note da controllare: ingressi Samsung multi-comando (`TV` = Exit,Exit,InputTv → tenuto solo l'ultimo), ingressi via menu Source (non migrati), long/double press non importati, comandi del secondo trasporto (TV Samsung transport 33 IR+BT), **Bluetooth (Shield) da riaccoppiare** (stack BT nuovo), ID dispositivo accorciati a 4 byte per l'RF.
4. **Ricostruzione manuale** delle lacune: riaccoppiare lo Shield via Bluetooth in Harmony-NG; verificare Onkyo/IR repeats e porte blaster (in alternativa/complemento il plugin `onkyo-eiscp` di PR #49 controlla l'Onkyo via eISCP e riporta lo stato live come device plugin); aggiungere a mano ingressi/passi mancanti; controllo di ciascuna attività e device:
   - `Guarda TV` — Samsung TV + Onkyo;
   - `Shield` — Samsung TV + Shield (BT) + Onkyo;
   - `Ascolta musica` — Shield + TV HDMI 2 + Onkyo Game;
   - `Condizionatore` — Samsung AC IR;
   - `TV Factory Menu` — comandi IR diretti.
5. **Telecomando**: col firmware stock non comanda un Hub Harmony-NG → Fase 4 subito dopo. Poi verifica pairing RF (slot 1), mappe attività/device migrate, tasti schermo, tasti tenuti, **Home Control 1–4 e +/−** (oggi la migrazione li scarta: PR in preparazione).
- [ ] Gate: tutte le 4 attività partono e si fermano correttamente, i 5 device rispondono, il remoto comanda le attività; nessuna perdita di config rispetto al censimento.

### Fase 3 — `harmony-remote` (APK Android, desktop, CLI) e integrazioni (in parallelo, prima del cutover)

> **Stato 2026-12-18:** backend Harmony-NG in `harmony-core` sul branch `feat/harmony-ng` di harmony-remote (commit a1e26a0, non ancora unito né pushato). `HubClient` passa da solo a NG (remoteId `ng`, o Hub trovato su :8089 al primo `connect`) e traduce config (inventario + attività + mappa slot 1), stato, tasti/hold, sleep timer, Aiuto e canali nel modello Logitech: GUI, CLI e APK senza cambiare l'FFI. `harmony mock-ng` simula l'Hub NG con la nostra config migrata (`testdata/ng`). Provato su mock: CLI, GUI desktop (Xvfb), APK debug su emulatore; Hub stock invariato (status ~70 ms). Dettagli e differenze: `harmony-remote/docs/HARMONY_NG.md`. Restano: discovery mDNS, token admin dall'app, `device_state`/`activity-keys`, Home Assistant (punto 4), prova sull'Hub vero dopo la Fase 2.

1. **Backend Harmony-NG in `harmony-core`** (feature-detect, si tiene anche il backend stock :8088):
   - discovery mDNS `_harmony-ng._tcp` (+ fallback IP/porta 8089); `GET /health`, `GET /api/status` (versione, capability, auth);
   - `GET /api/inventory`, `/api/devices`, `/api/device-commands?deviceId=`, `/api/activities`, `GET /api/activity`;
   - `POST /api/activity` / `/api/poweroff` (avvio/stop), `/api/sleep-timer`;
   - tasti: `POST /api/ir-send` con `press`/`hold`/`release` (o `wait`), `/api/activity-key` per slot/attività;
   - stato live: WebSocket `/ws` (snapshot + eventi `activity`, `device_state`, `device_command`, `sleep_timer`), `/api/device-state`;
   - preferiti: `/api/favorites`; Help/Fix-it: `/api/activity/help`; IR raw/capture se serve (`/api/ir-raw`, `/api/capture`).
2. **Funzioni nostre da preservare**: stato live Onkyo via eISCP (indipendente dall'Hub; su Harmony-NG il plugin `onkyo-eiscp` lo riporta anche come `device_state` dell'Hub via WebSocket `/ws`), Fix-it/Aiuto, sleep timer, gesture touchpad, widget/notifiche Android, desktop GUI, `harmony` CLI, mock-hub (aggiungere fixture Harmony-NG).
3. **Build**: APK Android firmato (`gradle assembleRelease`) + desktop; test con Hub su Harmony-NG e test offline con fixture/mock.
4. **Home Assistant**: sostituire l'integrazione core Harmony con `ha-harmony-ng` (HACS, WebSocket :8089) oppure, solo in transito, tenere lo shim legacy :8088. Riesportare entità/automazioni che usano `Remote.sala`; verificare anche integrazione `onkyo` (resta).
5. **Contorno**: `harmony.py` (se ancora usato da script/alias), scorciatoia Hyprland `Super+\`, docs e wiki.
- [ ] Gate: APK e desktop comandano l'Hub su Harmony-NG (attività, tasti, stato, Onkyo live), HA controlla le attività.

### Fase 4 — Telecomando con schermo (obbligatoria, stessa finestra della Fase 2)

- Backup del remoto stock (`remote/setup_remote.py` / `backup`).
- Flashing firmware Harmony-NG del remoto (`remote/deploy_remote.py`, sperimentale, con batteria carica e watchdog): framebuffer UI, number pad, gesture, temi, battery optimization.
- Rollback al firmware remoto stock (guida `docs/FIRST_INSTALL_REMOTE.md` §7).
- Gate: remoto funziona per una settimana; altrimenti rollback del solo remoto.

### Fase 5 — Cutover, rollback e chiusura

- Finestra di manutenzione (sala inutilizzata), freeze delle modifiche config.
- **Rollback Hub**: `python3 tools/rollback_kernel6.py 192.168.1.101 backups/<hub>-<data>` (richiede il backup raw della Fase 1); `restore_stock.py` per la config stock; emergency boot dopo 5 boot falliti; factory reset hardware (tiene il 6.18); console seriale (UART) per kernel rotto; in ultima istanza programmatore SPI.
- Post-cutover: spegnere shim legacy se acceso, rimuovere file/script stock non più usati, aggiornare `firmware.md`, wiki e memoria progetto, annotare versione Harmony-NG e backup nel manifest.

## 3b. Requisiti di Marco e PR upstream necessarie (2026-12-18)

Devono funzionare dopo la migrazione (analisi completa: candidati PR, in preparazione):
- **Home Control 1–4, +/−** del telecomando: firmware remoto NG e hub_rf li conoscono già (`Ha1`–`Ha4`, rocker); manca l'alias in `migrate_hub_configs.py` → PR piccola.
- **Dispositivi multi-trasporto, anche misti** (IR+BT come la TV Samsung transport 33, IR+rete, …): convertirli in device *Combined* invece di "solo IR" (issue upstream #51 chiusa prima che esistesse Combined); bug collegato in `sanitize_devices_json` che perde i campi Combined/macro → PR media.
- **Ingressi a più comandi** (Onkyo FM/AM, TV via menu Source): ingressi-macro; serve prima che l'orchestratore espanda le macro nei passi dell'attività, discussione col maintainer (#452, #735) → serie di PR.
- **Aiuto** con stato atteso per dispositivo e correzione singola (roadmap 3.8, progetto già approvato in `ACTIVITY_FSM_DESIGN.md` §10).
- Da fare **prima** della Fase 2 o rieseguire la migrazione dopo il merge (`migrate_hub_configs.py` sui file del backup).

## 4. Rischi e mitigazioni

| Rischio | Mitigazione |
|---|---|
| Brick / kernel non parte | Backup raw partizioni + `rollback_kernel6.py`; leggere issue #681 e note emergency boot prima; alimentatore originale; non interrompere corrente |
| Perdita configurazione | Dump JSON risorse + tar `/data` + migrazione provata in locale con warning; ricostruzione manuale delle lacune |
| Shield Bluetooth perso | Riaccoppiamento in Harmony-NG (Fase 2.4) |
| Remoto non compatibile | Tenere firmware remoto stock in Fase 2; Fase 4 solo dopo backup e con rollback |
| App/HA fermi | Fase 3 prima del cutover; shim legacy :8088 come rete di sicurezza temporanea |
| Wi-Fi / rete | Wi-Fi via USB (`set_wifi_usb.py`); cavo ethernet/USB disponibile; IP statico su OpenWrt da riconfigurare se cambia |
| Versione pre-release con bug | Scegliere l'ultima release, leggere issue aperte, non usare commit non rilasciati; tenere il backup raw |

## 5. Ordine consigliato e tempi

1. Fase 0 + Fase 1 (backup) — un pomeriggio.
2. Fase 3 (sviluppo app) in parallelo, sul Hub ancora stock — giorni.
3. Fase 2 (root + 6.18 + migrazione) e test — finestra di manutenzione.
4. Fase 5 (cutover e verifiche) — stesso giorno.
5. Fase 4 (remoto) — settimana successiva, se si vuole.
