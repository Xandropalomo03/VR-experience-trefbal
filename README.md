<h1 align="center">VR-experience-trefbal</h1>

<p align="center">
  Een VR-trefbalspel in Unity waarin je tegen een AI-tegenstander speelt die met ML-Agents is getraind.
  <br />
  Drie aparte modellen (ontwijken, vangen, gooien) en een coördinator die bepaalt welk model aan zet is.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6000.3.9f1-black.svg" alt="Unity 6000.3.9f1" />
  <img src="https://img.shields.io/badge/ML--Agents-4.0.3-blue.svg" alt="ML-Agents 4.0.3" />
  <img src="https://img.shields.io/badge/XR%20Interaction%20Toolkit-3.3.1-lightgrey.svg" alt="XR Interaction Toolkit 3.3.1" />
  <img src="https://img.shields.io/badge/OpenXR-1.16.1-lightgrey.svg" alt="OpenXR 1.16.1" />
  <img src="https://img.shields.io/badge/render%20pipeline-URP%2017.3-lightgrey.svg" alt="URP 17.3" />
</p>

---

## Waarom VR-experience-trefbal

Eén reinforcement-learning-model dat tegelijk moet leren ontwijken, vangen en gooien, krijgt een
moeilijk leerprobleem: de drie taken vragen andere observaties, andere acties en een andere
beloning. Een tegenstander met vaste scripts is dan weer voorspelbaar.

Dit project splitst de tegenstander daarom op in drie afzonderlijk getrainde ML-Agents-modellen
(`dodge`, `catch`, `throw`). Een `MatchCoordinator` kijkt naar de bal in het veld en kiest welk
model de agent op dat moment bestuurt; een `BrainSwitcher` wisselt tussen de modellen zonder de
sensoren van ML-Agents stuk te maken. Zonder naderende bal loopt de agent rustig rond in zijn
eigen helft (`AgentIdleMovement`). De speler gooit met een VR-controller een bal naar de agent;
een scorebord houdt bij wie wie raakt.

## Onderdelen

| Onderdeel | Script(s) | Wat het doet |
|---|---|---|
| Dodge-agent | `DodgeballAgent` | Ontwijkt inkomende ballen; continue beweging in X/Z, `RayPerceptionSensor` + 2 snelheidsobservaties |
| Catch-agent | `CatchAgent` | Draait naar −45°/0°/+45° en beslist wanneer hij vangt (discrete acties, alleen ray-perceptie) |
| Throw-agent | `ThrowingAgent`, `ThrowableBall`, `Target` | Mikt en gooit naar een doel; 12 observaties, 5 continue acties + een gooi-trigger; getraind met curriculum learning |
| Spelverloop | `MatchCoordinator` | Toestandsmachine idle → dodge/catch → throw → idle op basis van de naderende bal |
| Model wisselen | `BrainSwitcher` | Zet één `Agent`-component aan, de andere twee uit, en draagt positie en rotatie over |
| Idle-beweging | `AgentIdleMovement` | Laat de agent rondlopen in zijn eigen helft als er niets te doen is |
| VR-gooien | `VRBallThrow` | Middelt de handsnelheid over enkele frames en geeft die mee bij het loslaten van een `XRGrabInteractable` |
| Score | `ScoreManager`, `BallScore` | Telt een punt voor de AI als een bal de speler (tag `Player`) raakt, en voor de speler als een bal de agent (tag `Agent`) raakt |
| Training | `BallSpawner`, `BallSpawner_Catching`, `ArenaDuplicator` | Spawnt ballen in trainingsarena's en kloont een arena drie keer voor parallelle training |
| Test en debug | `TestBallThrower`, `DebugLogger` | Bal lanceren met spatie zonder VR-bril; logbestand per sessie in `Logs/` |

Details per script staan in [Assets/Scripts/README.md](Assets/Scripts/README.md).

## Hoe het werkt

```mermaid
graph TB
    player(["Speler<br/>VR-headset + controllers"])

    subgraph unity ["Unity-scene vr-omgeving-test"]
        direction TB
        xr["XR Origin + VRBallThrow<br/>Bal grijpen en gooien"]
        coord["MatchCoordinator<br/>Toestand: idle / dodge / catch / throw"]
        switcher["BrainSwitcher<br/>Agent.enabled-toggle + transform-overdracht"]
        idle["AgentIdleMovement<br/>Rondlopen in eigen helft"]
        dodge["DodgeballAgent<br/>DodgeballAgent.onnx"]
        catch["CatchAgent<br/>CatchAgentV2.onnx"]
        throw["ThrowingAgent<br/>ThrowingAgent_v3.onnx"]
        score["ScoreManager + BallScore<br/>Scorebord (TextMeshPro)"]
    end

    player -->|bedient| xr
    xr -->|gooit bal| coord
    coord -->|geen bal| idle
    coord -->|kiest model| switcher
    switcher --> dodge
    switcher --> catch
    switcher --> throw
    catch -->|CatchFinished| coord
    throw -->|ThrowFinished| coord
    throw -->|gooit terug| player
    xr -->|treffers| score
    throw -->|treffers| score

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#438dd5,color:#fff,stroke:#2d6ca8
    classDef model fill:#7f8c8d,color:#fff,stroke:#606b6d

    class player person
    class xr,coord,switcher,idle,score container
    class dodge,catch,throw model
```

`MatchCoordinator` zoekt elke physics-stap naar een bal met tag `Ball` die binnen
`activationDistance` (standaard 8 m) op de agent afkomt. Komt er een bal aan, dan kiest hij met
kans `catchChance` (standaard 0,7) voor vangen, anders voor ontwijken. Een geslaagde vangst
schakelt naar het throw-model, dat zelf een nieuwe bal krijgt en terugmikt richting de speler.
Omdat het throw-model op doelen van 4 tot 8 m is getraind, klemt de coördinator het mikpunt tot
`maxThrowTargetDistance` (standaard 7 m). Na een worp, een mislukte vangst of een time-out gaat
de agent terug naar idle.

Idle en dodge delen dezelfde body: de coördinator pauzeert het dodge-model via de
`DecisionRequester` in plaats van `Agent.enabled`, zodat er geen nieuwe episode start (die zou de
agent teleporteren en ballen verwijderen). Catch en throw hebben elk een eigen body die de
`BrainSwitcher` aan- en uitzet. In de VR-scene staat `gameMode` aan op de dodge- en throw-agent,
zodat een treffer of worp de episode niet beëindigt.

## Trainingsresultaten

TensorBoard-grafieken (cumulatieve beloning) van de trainingsruns, zoals ze in de repo staan:

<p align="center">
  <img src="images/image-2.png" alt="TensorBoard catch-agent" width="800" />
  <br /><em>Catch-agent: afgevlakte beloning ongeveer 0,91 na 450k stappen</em>
</p>

<p align="center">
  <img src="images/image-3.png" alt="TensorBoard dodge-agent" width="800" />
  <br /><em>Dodge-agent: beloning ongeveer 2,37 na 500k stappen</em>
</p>

<p align="center">
  <img src="images/image-4.png" alt="TensorBoard throw-agent" width="800" />
  <br /><em>Throw-agent: beloning ongeveer 0,21 na 1,14M stappen</em>
</p>

Het trainingsverloop van de dodge-agent (onder andere het lokale optimum van versie 5, waarin de
agent altijd naar de linkermuur liep) staat in [docs/notes.md](docs/notes.md); de andere agents
zijn te volgen via de git-geschiedenis.

## Tech stack

| Laag | Technologie |
|---|---|
| Engine | Unity `6000.3.9f1` (Universal Render Pipeline 17.3.0) |
| AI | Unity ML-Agents 4.0.3 (PPO), modellen als `.onnx` in `Assets/Models/` |
| VR | XR Interaction Toolkit 3.3.1, XR Plugin Management 4.6.0, OpenXR 1.16.1 (loader actief voor Standalone) |
| Input | Input System 1.18.0, Active Input Handling op "Both" (de debugtoetsen gebruiken de oude `Input`-API) |
| UI | TextMesh Pro (scorebord) |
| Training | `mlagents-learn` met de configuraties in `config/` (zie [docs/reproduce.md](docs/reproduce.md)) |

## Gebruiken

1. Open de map in Unity Hub met editorversie `6000.3.9f1`. Unity haalt de packages uit
   `Packages/manifest.json` zelf op.
2. Open `Assets/Scenes/vr-omgeving-test.unity`: daarin staat de volledige speelbare loop
   (XR Origin, de drie agents, `MatchCoordinator`, `BrainSwitcher`, scorebord).
3. Start Play Mode met een OpenXR-headset, of test zonder bril met `TestBallThrower`
   (spatie lanceert een bal naar de agent).

### Scenes

| Scene | Inhoud |
|---|---|
| `vr-omgeving-test.unity` | Hoofdscene: speelbare VR-scene met alle drie de agents en de match-loop; eerste scene in de build-instellingen |
| `vr-omgeving.unity` | VR-omgeving met XR Origin, scorebord en gooibare ballen, zonder agents |
| `MultiBrainScene.unity` | Multi-brain-scene zonder VR: drie agents, `BrainSwitcher`, `MatchCoordinator`, `TestBallThrower` |
| `TrainingScene.unity` | Training van de dodge-agent (`BallSpawner`) |
| `catching training.unity` | Training van de catch-agent (`BallSpawner_Catching`) |
| `ThrowingTrainingScene.unity` | Training van de throw-agent (`Target`, `ArenaDuplicator` kloont de arena naar vier) |
| `SampleScene.unity` | Standaardscene uit het Unity-sjabloon |

### Toetsen in de editor

| Toets | Script | Effect |
|---|---|---|
| `1` / `2` / `3` | `BrainSwitcher` | Wissel handmatig naar dodge / catch / throw |
| Spatie | `TestBallThrower` | Lanceer een testbal naar de agent |
| Zie `Heuristic()` per agent | `DodgeballAgent`, `CatchAgent`, `ThrowingAgent` | Agent zelf besturen als het Behavior Type op Heuristic Only staat |

## Zelf trainen

De trainingsconfiguraties staan in `config/`. De sleutel onder `behaviors:` komt overeen met de
Behavior Name in de agent-prefab:

| Configuratie | Behavior Name | Kern |
|---|---|---|
| [config/dodgeball_dodge.yaml](config/dodgeball_dodge.yaml) | `DodgeballAgent` | PPO, 3 lagen × 256, 500k stappen |
| [config/catchingconfig.yaml](config/catchingconfig.yaml) | `CatchAgent` | PPO, 2 lagen × 128, 800k stappen |
| [config/throwing.yaml](config/throwing.yaml) | `Throwing` | PPO, 2 lagen × 256, 1,5M stappen, curriculum van 7 lessen (doel van 4 naar 8 m, kleiner, bewegend, met worp-ruis) |

De stappen en `mlagents-learn`-commando's staan in [docs/reproduce.md](docs/reproduce.md).

## Documentatie

| Document | Inhoud |
|---|---|
| [Assets/Scripts/README.md](Assets/Scripts/README.md) | Alle scripts: agents, match-loop, brain switching, training- en VR-hulpscripts |
| [docs/reproduce.md](docs/reproduce.md) | Training reproduceren: werkwijze en `mlagents-learn`-commando's per agent |
| [docs/codebase-audit.md](docs/codebase-audit.md) | Momentopname van de agents vóór de multi-brain-opzet (observaties, acties, inconsistenties) |
| [docs/notes.md](docs/notes.md) | Werknotities bij de dodge-training |
| [vr-trefbal-presentatie.html](vr-trefbal-presentatie.html) | Presentatie van het project (HTML) |

## Bekende beperkingen

- Er zijn geen tests en geen CI-workflow.
- `TestBallThrower` is volgens zijn eigen commentaar een tijdelijk hulpmiddel.
- [docs/codebase-audit.md](docs/codebase-audit.md) beschrijft een oudere stand van de code.
