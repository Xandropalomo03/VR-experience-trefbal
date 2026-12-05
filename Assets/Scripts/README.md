# Scripts

Alle eigen C#-code van het project: de drie ML-Agents-agents, de match-loop die bepaalt welke
agent aan zet is, de VR- en scorescripts, en de hulpscripts voor training en debugging.
Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt in |
|---|---|---|
| [BaseSportAgent.cs](BaseSportAgent.cs) | Abstracte basisklasse: cachet `Rigidbody`, `Collider` en de arena-parent | alle drie de agents |
| [DodgeballAgent.cs](DodgeballAgent.cs) | Dodge-agent | `AgentDodge.prefab` |
| [CatchAgent.cs](CatchAgent.cs) | Catch-agent, vuurt `CatchFinished(bool)` | `AgentCatch.prefab` |
| [Throwing/ThrowingAgent.cs](Throwing/ThrowingAgent.cs) | Throw-agent, vuurt `ThrowFinished` | `AgentThrow.prefab` |
| [Throwing/ThrowableBall.cs](Throwing/ThrowableBall.cs) | Bal van de throw-agent: vastgehouden of gegooid, meldt raak of mis | `Ball_Throw.prefab` |
| [Throwing/Target.cs](Throwing/Target.cs) | Doel voor de throw-agent; grootte, afstand en beweging komen uit het curriculum | `ThrowingTrainingScene`, `MultiBrainScene`, `vr-omgeving-test` |
| [MatchCoordinator.cs](MatchCoordinator.cs) | Toestandsmachine idle / dodge / catch / throw | `MultiBrainScene`, `vr-omgeving-test` |
| [BrainSwitcher.cs](BrainSwitcher.cs) | Wisselt de actieve agent via `Agent.enabled` | `MultiBrainScene`, `vr-omgeving-test` |
| [AgentIdleMovement.cs](AgentIdleMovement.cs) | Rondlopen in de eigen helft zolang er geen bal nadert | `MultiBrainScene`, `vr-omgeving-test` |
| [VRBallThrow.cs](VRBallThrow.cs) | Gooisnelheid voor een `XRGrabInteractable`-bal: gemiddelde handsnelheid over de laatste `velocityFrames` frames, maal `throwMultiplier`, begrensd op `maxSpeed` | `vr-omgeving`, `vr-omgeving-test` |
| [ScoreManager.cs](ScoreManager.cs) | Score speler en AI, toont die op twee `TextMeshPro`-velden | `vr-omgeving`, `vr-omgeving-test` |
| [BallScore.cs](BallScore.cs) | Geeft een punt bij een botsing met tag `Player` of `Agent` | `Ball.prefab`, `Ball_Throw.prefab`, VR-scenes |
| [Ball.cs](Ball.cs) | Dodge-trainingsbal: verdwijnt na 4 s, meldt een treffer aan `DodgeballAgent` | `Ball.prefab` |
| [BallSpawner.cs](BallSpawner.cs) | Spawnt dodge-ballen vanuit instelbare hoeken rond de arena, gemikt op de agent met wat ruis | `TrainingScene`, `MultiBrainScene`, `vr-omgeving-test` |
| [Ball_catching.cs](Ball_catching.cs) | Catch-trainingsbal (`Ball_Catching`): verdwijnt na 5 s en meldt dat aan de spawner | `catching ball.prefab` |
| [BallSpawner_catching.cs](BallSpawner_catching.cs) | Spawnt één bal tegelijk op een willekeurige X-positie (`BallSpawner_Catching`) | `catching training`, `MultiBrainScene`, `vr-omgeving-test` |
| [ArenaDuplicator.cs](ArenaDuplicator.cs) | Kloont de arena drie keer (offsets van 15 m) voor parallelle training; alleen aan in `ThrowingTrainingScene` | `TrainingScene`, `ThrowingTrainingScene`, `MultiBrainScene`, `vr-omgeving-test` |
| [TestBallThrower.cs](TestBallThrower.cs) | Tijdelijk: lanceert met spatie een bal naar de agent, zonder VR-bril | `MultiBrainScene`, `vr-omgeving-test` |
| [DebugLogger.cs](DebugLogger.cs) | Statische logger naar `Logs/multibrain-<tijdstempel>.log` en de Unity-console | `BrainSwitcher`, `MatchCoordinator`, agents |

De kolom "Gebruikt in" is afgeleid van de script-GUID's in de scenes en prefabs.

## De match-loop

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Catch: bal nadert (kans catchChance)
    Idle --> Dodge: bal nadert (anders)
    Dodge --> Idle: returnToIdleDelay zonder naderende bal
    Catch --> Throw: CatchFinished(true)
    Catch --> Idle: CatchFinished(false) of catchTimeout
    Throw --> Idle: ThrowFinished of throwTimeout
```

`MatchCoordinator` verwerkt de events van de agents niet meteen: `CatchFinished` en
`ThrowFinished` vuren midden in een collision- of episode-callback. De coördinator zet een vlag en
wisselt pas in de volgende `FixedUpdate`.

| Instelling | Standaard | Doel |
|---|---|---|
| `activationDistance` | 8 m | Binnen deze horizontale afstand telt een bal mee |
| `minBallSpeed` / `minApproachSpeed` | 0,5 / 1 m/s | Gestopte of wegrollende ballen negeren |
| `catchChance` | 0,7 | Kans op vangen in plaats van ontwijken |
| `returnToIdleDelay` | 1,5 s | Voorkomt heen-en-weer wisselen tussen idle en dodge |
| `catchTimeout` / `throwTimeout` | 3 / 8 s | Vangnet als een poging niet afrondt |
| `maxThrowTargetDistance` | 7 m | Klemt het mikpunt binnen het getrainde bereik van het throw-model |
| `playerTag` | `Player` | Speler waarop de throw-agent terugmikt; ontbreekt die, dan mikt hij naar de herkomst van de bal |

## `BrainSwitcher.cs`

De drie agent-GameObjects blijven altijd actief; alleen de `Agent`-component wordt aan- of
uitgezet. Een eerdere versie zette het hele GameObject uit en kreeg daardoor een
`NullReferenceException` in `Agent.UpdateSensors` (de `RayPerceptionSensorComponent` maakt zijn
sensor niet opnieuw aan). Het commentaar bovenaan het script beschrijft de oorzaak.

| Functie | Doel |
|---|---|
| `InitializeBrains()` | Zet bij het starten alle drie de agents enkele frames aan zodat ze initialiseren, en kiest daarna de dodge-agent |
| `SwitchTo(GameObject)` / `SwitchToBrain(string)` | Wisselt naar `dodge`, `catch` of `throw` en neemt positie en rotatie van de vorige agent over |
| `SetAgentEnabled()` | Zet `Agent.enabled`, renderers en colliders; zet de snelheid van een geparkeerde body op nul |
| `LateUpdate()` | Houdt de inactieve bodies op de positie van de actieve body |

Toetsen `1`, `2` en `3` wisselen handmatig. Per agent kan een support-object (spawner, doel)
worden meegeschakeld.

## De agents

### `DodgeballAgent.cs`

| Onderdeel | Inhoud |
|---|---|
| Observaties | 2 vectorobservaties (snelheid X en Z in het lichaamsframe, gedeeld door `moveSpeed`) + `RayPerceptionSensor` op de prefab |
| Acties | 2 continue acties: beweging X en Z |
| Beloning | +0,01 per stap, −1 bij een treffer (via `Ball.OnCollisionEnter`) |
| `gameMode` | Aan: geen teleport bij een nieuwe episode en geen `EndEpisode` bij een treffer |

### `CatchAgent.cs`

| Onderdeel | Inhoud |
|---|---|
| Observaties | 1 placeholder-observatie; de rest komt van de `RayPerceptionSensor` |
| Acties | Discreet: rotatie (−45°, 0°, +45°) en vangpoging (ja/nee) |
| Beloning | +1 bij een bal in de vangzone tijdens een vangpoging, −1 zonder poging of bij een harde botsing, −0,02 per vangpoging, −0,001 per rotatiewissel |

### `Throwing/ThrowingAgent.cs`

| Onderdeel | Inhoud |
|---|---|
| Observaties | 12, in het frame van de arena: relatieve positie en snelheid van het doel, eigen rotatie (sin/cos), bal vast, tijd in episode, afstand, doelgrootte, hoek naar het doel (sin/cos) |
| Acties | 5 continu (beweging X/Z, mikrichting, gooihoek 20–60°, kracht 6–14) + 1 discreet (gooien) |
| Beloning | −0,0002 per stap; tot +0,002 per stap voor mikken binnen 30°; raak +0,7, of +1,5 binnen 0,2 m van het midden, plus tot +0,3 nabijheidsbonus; mis −0,1 plus tot +0,5 op basis van de dichtste nadering; −0,1 als hij nooit gooit |
| Curriculum | Leest `target_distance`, `target_size`, `target_speed` en `throw_noise` uit de omgevingsparameters (zie `config/throwing.yaml`) |
| `gameMode` | Aan: geen teleport, beweging beperkt tot 1,5 m rond de startpositie en binnen ±4,5 m, één worp per episode |

Het model `ThrowingAgent_v3.onnx` verwacht 12 observaties; de prefab staat nog op 10 en
`ThrowingAgent_v2.onnx`, de scenes overschrijven dat naar 12 en v3.

## Uitbreiden

- **Nieuw model voor een bestaande agent:** zet het `.onnx`-bestand in `Assets/Models/` en kies
  het in de Behavior Parameters. Pas de vectorobservatiegrootte aan als `CollectObservations`
  verandert.
- **Een agent in de game-scene:** laat `gameMode` aanstaan, anders teleporteert de agent bij
  elke wissel.
- **Een vierde brain:** `BrainSwitcher` en `MatchCoordinator` kennen alleen `dodge`, `catch` en
  `throw` als vaste velden; een extra brain vraagt aanpassingen in beide.

## Tests

Er zijn geen tests. Het `com.unity.test-framework`-package is geïnstalleerd, maar er staan geen
testassemblies in het project.

## Bekende beperkingen

- `TestBallThrower` is bedoeld als tijdelijk hulpmiddel tot VR-gooien werkt.
- `MatchCoordinator.GetIncomingBall()` roept elke physics-stap `FindGameObjectsWithTag` aan.
- `ScoreManager` is een eenvoudige singleton (`Instance`) zonder bescherming tegen een tweede
  exemplaar.
- `DebugLogger` schrijft bij elke sessie een nieuw bestand in `Logs/` (genegeerd door `.gitignore`).
