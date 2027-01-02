# DPS Metric

DPS Metric is a combat meter for Guild Wars 2. It shows damage, healing, barriers and boons, and lets you review previous fights.

[Download DPS Metric](https://github.com/cbart-cmd/gw2addonsreleases/releases) and follow the instructions in `readme.txt`. Choose one installation method.

- **Nexus** — Install `dps_metric.dll` in addons folder (search your `Gw2-64.exe` file, you will see the addons folder there), then load it through Nexus. The Direct update provider checks `dps_metric.dll.md5` for updates.
- **ArcDPS** — Place `dps_metric.dll` next to `Gw2-64.exe`.
- **Standalone** — Place `d3d11.dll` next to `Gw2-64.exe` if you do not use another loader.

## Acknowledgements

DPS Metric was developed with extensive AI assistance. We are grateful to the developers of the following projects for their work and inspiration.

- https://github.com/gw2bgdm/gw2bgdm
- https://github.com/ibhagwan/gw2bgdm-osx
- https://www.deltaconnected.com/arcdps/x64/
- https://github.com/Krappa322/arcdps_healing_stats
- https://github.com/knoxfighter/GW2-ArcDPS-Boon-Table

## Evolution of this project 
We started creating an addon for personal use, so when ArcDPS did not work we could have our own. BGDM helped a lot on that. With the arrival of AI, we decided to try and get also squad members info, and we built a memory scanner where we could move the pointers in real time, and that's how we found how groups and squads work. Then we implemented all the wiki formulas, to realize after around 100 tests that some info came ingame, so we rebuilt the engine from start. Evtc logs have been the holy grail of this project, as having ArcDPS logs to compare has been invaluable help. We have used IA to test diferences in evtc logs, checked with other players differences, etc, hundreds of tests to get what we have now.
Damage and healing is quite similar to ArcDPS now.

## How DPS Metric Works

DPS Metric is a modular combat analysis addon for Guild Wars 2. It can operate independently or alongside ArcDPS, providing real-time combat statistics through a shared event interface.

### Architecture

```mermaid
flowchart TD
    GW["Guild Wars 2"]
    ARC["ArcDPS"]

    GW --> HOOK["Native Event Capture"]
    GW --> MEM["Read-Only Memory Access"]
    GW --> ARC

    HOOK --> EV["Event Normalization"]
    MEM --> DAT["Players, Equipment, Attributes,<br/>Traits and Skill Data"]

    ARC --> API["ArcDPS API<br/>combat · combat_local"]

    EV --> MOTOR
    DAT --> MOTOR
    API --> MOTOR

    subgraph MOTOR["Combat Processing Engines"]
        D["Direct Damage"]
        C["Conditions and Periodic Damage"]
        H["Healing and Barrier"]
        B["Boons and Support"]
        R["Life Stealing"]
        DOWN["Downstates, Kills and Deaths"]
        CR["Timeline and Burst"]
    end

    MOTOR --> CHANNEL["Shared ArcDPS-Compatible<br/>Event Interface"]
    EV --> EVTC["EVTC Writer"]
    MOTOR --> EVTC

    CHANNEL --> UI["Real-Time UI and Skins"]
    CHANNEL --> REPORT["Combat Reports"]

    EVTC --> FILE["EVTC / ZEVTC Files"]
    FILE --> HISTORY["Combat History and Replay"]
    FILE --> EI["Elite Insights / dps.report"]

    HISTORY --> REPORT

    WEB["Official GW2 Public API"] --> GUILD["Guild Claims and WvW Matches"]
    GUILD --> UI

    style GW fill:#265a85,color:#fff
    style MOTOR fill:#183b32,color:#fff
    style CHANNEL fill:#75428a,color:#fff
    style EVTC fill:#945b20,color:#fff
    style UI fill:#265a85,color:#fff
```

### Data Sources

| Source | Purpose |
| --- | --- |
| Native game events | Damage, healing, buff applications, removals, skill activations and combat states. |
| Read-only game memory | Player identities, positions, equipment, attributes, traits and skill coefficients. |
| ArcDPS API | Combat events when running alongside ArcDPS. |
| Official GW2 Public API | Guild information, objective claims and WvW match tracking. |
| Internal data tables | Fallback formulas and coefficients when game data is unavailable. |

### Combat Engines

| Engine | Responsibilities |
| --- | --- |
| **Direct Damage** | Hits, critical strikes, absorbed damage and attribution. |
| **Conditions** | Stacking, duration, periodic damage, movement and modifiers. |
| **Healing and Barrier** | Healing output and barrier generation. |
| **Boons** | Duration, intensity, generation and uptime. |
| **Support** | Condition cleanses, boon removal and support contributions. |
| **Life Stealing** | Triggers, probabilities, internal cooldowns and attribute scaling. |
| **Downstates** | Downstate contribution, kills and deaths. |
| **Timeline** | Skill rotations, combat sequences and burst analysis. |
| **EVTC Writer** | Combat event serialization and log generation. |
| **Combat History** | Parsing and reconstruction of previous encounters. |

### Standalone and ArcDPS Compatibility

DPS Metric supports two operating modes through a shared event interface.

```mermaid
flowchart LR
    A["With ArcDPS"] --> B["ArcDPS API"]
    C["Standalone"] --> D["Native Capture and Combat Engines"]
    D --> E["ArcDPS-Compatible API"]
    B --> F["Shared Event Interface"]
    E --> F
    F --> G["UI, Skins and Reports"]
```

All windows and skins consume the same event interface, allowing the presentation layer to remain independent of the underlying capture method.

### Design Principles

- **Read-only game data access** — Game data is read without modifying its contents.
- **Measured damage takes priority** — Calculations are used when direct combat values are unavailable.
- **Shared combat logic** — Combat calculations are centralized and reused across the interface and EVTC writer.
- **Modular architecture** — Data capture, combat processing, visualization and storage are separate components.
- **ArcDPS compatibility** — Supports both standalone operation and integration with ArcDPS.
- **EVTC support** — Generates combat logs compatible with Elite Insights and dps.report.
- **Asynchronous processing** — Combat log storage and external API requests run outside the rendering path.

## Internet connections

- Developer access. If your account has a local developer credential,
  DPS Metric sends it and your GW2 account name over HTTPS for verification.
  Otherwise, it skips this check. Only authorized developers can use live
  memory diagnostics to investigate problems after GW2 updates.
- Game assets. DPS Metric downloads missing images and voices to
  Documents\Guild Wars 2\addons\dps_metric\interface on startup.
  You can replace files with your own or delete them to restore originals.
- Updates. DPS Metric checks GitHub for new releases. Nexus handles
  updates when installed.
- Online games. When enabled, challenges share player availability and
  moves using hashed identifiers. Gachapon syncs your collection.
  The server counts users and game activity.
- Guild lookups use the official GW2 API.

DPS Metric does not upload combat logs or memory dumps.

## If your computer says this is a virus

We've realized that if you have Windows 11 with Smart App Control, it says that according to Machine Learning ("!ml") it has a trojan called Trojan:Win32/Wacatac.C!ml. It is a false positive, and you can check it with any antivirus you want, it's onle Smart App Control that somehow thinks it is.

Check the DLL with Virustotal and you will see it has no virus: https://www.virustotal.com/gui/file/52e8134c91c897ae40c362180d9012245e13a04a74aa861339b276f4b28eb218?nocache=1.

We have submited a ticket to Microsoft to try to solve that false positive. Obviously, any DLL and EXE you download in your computer can have malware, so proceed at your own risk.
If you find any suspicious activity, open an issue and we will study and explain it.

## Third-party extensions

Like ArcDPS, DPS Metric reads game memory to collect combat data. When ArcDPS is running, DPS Metric uses its combat events instead of running a second combat reader. We keep the DPS Metric source code private to reduce the risk of someone adapting the reader to gain an unfair advantage.

We want extensions to make combat information easier to see and understand while limiting real-time alerts about actions you might otherwise miss. In World vs. World (WvW), DPS Metric waits about 2.6 seconds before sharing area events and other players’ combat data with extensions. This includes skills used by allies and opponents. Local events involving your own character can still arrive immediately.

## Accessibility and third-party add-ons

We added visual options to help players with low vision or other visual impairments. You can enlarge the interface, adjust colors, and make the cursor easier to spot.

We believe these options are unlikely to raise fair play concerns because they only change how information is displayed and are designed to improve readability without giving players a competitive advantage. This is our assessment, not an official statement from ArenaNet.

Using any third-party add-on, including DPS Metric, always carries some risk. We cannot eliminate that risk or guarantee that ArenaNet will allow its use.

## ArenaNet

If you’re with ArenaNet and would like to contact us about DPS Metric, please [open an issue in this repository](https://github.com/cbart-cmd/gw2addonsreleases/issues/new).
