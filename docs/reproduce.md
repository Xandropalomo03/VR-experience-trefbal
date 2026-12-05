# Training reproduceren

Terug naar de [hoofd-README](../README.md).

De drie agents worden getraind met de ML-Agents-trainer (`mlagents-learn`, Python-package
`mlagents`). Het project gebruikt het Unity-package `com.unity.ml-agents` 4.0.3; installeer een
Python-versie van `mlagents` die volgens de ML-Agents-documentatie bij die release hoort. De repo
legt zelf geen Python-versie vast.

## Werkwijze

1. Open de trainingsscene in Unity en zet het Behavior Type van de agent op **Default**.
2. Start de trainer vanuit de hoofdmap van het project met de juiste configuratie (zie hieronder).
3. Druk op Play in de Unity-editor zodra de trainer daarom vraagt.
4. Het model komt in `results/<run-id>/` terecht (genegeerd door `.gitignore`). Kopieer het
   `.onnx`-bestand naar `Assets/Models/` en kies het in de Behavior Parameters.

## Commando's

De `--run-id` is overal een voorbeeldnaam; kies zelf een naam per run.

| Agent | Trainingsscene | Behavior Name |
|---|---|---|
| Dodge | `Assets/Scenes/TrainingScene.unity` | `DodgeballAgent` |
| Catch | `Assets/Scenes/catching training.unity` | `CatchAgent` |
| Throw | `Assets/Scenes/ThrowingTrainingScene.unity` | `Throwing` |

```bash
# Dodge-agent (config/dodgeball_dodge.yaml)
mlagents-learn config/dodgeball_dodge.yaml --run-id=dodge_voorbeeld

# Catch-agent (config/catchingconfig.yaml)
mlagents-learn config/catchingconfig.yaml --run-id=catch_voorbeeld

# Throw-agent met curriculum (config/throwing.yaml)
mlagents-learn config/throwing.yaml --run-id=throw_voorbeeld
```

Een onderbroken run hervatten:

```bash
mlagents-learn config/throwing.yaml --run-id=throw_voorbeeld --resume
```

Voortgang bekijken (cumulatieve beloning, curriculumles):

```bash
tensorboard --logdir results
```

## Wat de configuraties vastleggen

| Configuratie | Netwerk | Stappen | Bijzonder |
|---|---|---|---|
| [dodgeball_dodge.yaml](../config/dodgeball_dodge.yaml) | 3 lagen × 256, geen normalisatie | 500k | Checkpoint elke 50k stappen, 10 bewaard |
| [catchingconfig.yaml](../config/catchingconfig.yaml) | 2 lagen × 128, genormaliseerd | 800k | — |
| [throwing.yaml](../config/throwing.yaml) | 2 lagen × 256, genormaliseerd | 1,5M | Curriculum van 7 lessen op `target_distance` (4 → 8 m), `target_size` (1,0 → 0,5), `target_speed` (0 → 2) en `throw_noise` (0 → 0,05) |

In `ThrowingTrainingScene` staat de `ArenaDuplicator` aan: die kloont de arena bij het starten
drie keer, zodat er vier arena's tegelijk trainen. In `TrainingScene` staat hij momenteel uit
(`duplicate` op false).
