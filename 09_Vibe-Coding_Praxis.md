# Vibe Coding in der Medizin – Praxis

*01.12.2026

**Diesmal gilt:** Wenig Theorie, viel Tippen. Die Grundlagen kamen letzte Woche – heute probiert jede:r die Prompts selbst aus.

**Ziele für heute:**
1. OpenCode läuft bei allen und alle haben mindestens einen eigenen Prompt geschrieben.
2. Alle haben die Agenten-Schleife (Planen → Handeln → Beobachten) live am eigenen Rechner gesehen.
3. Alle haben mindestens eine Aussage des Agenten selbst nachgeprüft.
4. Am Ende läuft bei möglichst vielen eine lokale Web-App mit Risikovorhersage.

---

## Zeitplan auf einen Blick

| Zeit | Block | Inhalt | 
|---|---|---|---|
| 0–7 | 1 | Ankommen, Setup-Check, Recap |
| 7–20 | 2 | Datensatz erkunden + selbst prüfen |
| 20–35 | 3 | Vorhersagemodell + kritisch nachfragen |
| 35–50 | 4 | Web-App bauen und testen |
| 50–60 | 5 | Reflexion und Abschluss | 

---

## Block 1: Ankommen und Setup-Check (0–7 min)

### Recap 

Agenten-Schleife an die Tafel/Folie:

```
Prompt → Planen → Handeln (Datei schreiben, Befehl ausführen, Webseite lesen)
           ↑                    ↓
           └──── Beobachten (Ausgabe / Fehlermeldung) ←┘
                       ↓ fertig
                 Zusammenfassung
```

Die drei Regeln (einmal vorlesen, dann weiter):
1. **Kontext schlägt Kürze.**
2. **Vertrauen ist gut, Prüfen ist Pflicht.**
3. **Iterieren statt neu anfangen.**

### Setup-Check

```bash
mkdir -p heart-project
cd heart-project
opencode
```

Im OpenCode-Fenster `/models` → bereitgestelltes Modell wählen, dann:

```
Sag in einem Satz, welches Modell du bist, und erstelle eine Datei hello.txt mit dem Inhalt "Setup funktioniert".
```

> **Handzeichen-Check:** „Wer sieht `hello.txt`?“ – Wer nicht: sofort zu einem Nachbarteam setzen. Fehlersuche nur in den Minuten 7–20 nebenbei, nicht für die ganze Gruppe.

**Wichtig für heute:** Die ganze Sitzung bleibt in **einer** OpenCode-Session. Der Agent erinnert sich an alles, was vorher passiert ist – das brauchen wir für Modell und App.

**Bedienung:**

| Aktion | Wie |
|---|---|
| Plan-Modus ↔ Build-Modus | `Tab` |
| Agenten unterbrechen | `Esc` |
| Modell wählen | `/models` |
| Neue Sitzung (nur im Notfall!) | `/new` |
| Beenden | `/exit` |

---

## Block 2: Den Datensatz erkunden (7–20 min)

### Kontext (2 min)

> **Sagen:** „Wir arbeiten mit dem Cleveland-Datensatz von 1988: 303 Patient:innen, die zur Koronarangiographie überwiesen wurden. Zielgröße ist, ob eine Stenose über 50 % vorliegt. Die Datei hat keine Kopfzeile, fehlende Werte sind mit Fragezeichen markiert.“

Spaltentabelle aus der letzten Sitzung (08_Vibe-Coding.md, Part 3) kurz einblenden, **nicht** vorlesen.

**Frage ans Plenum (30 Sekunden):** „Wer wird zur Koronarangiographie überwiesen? Was heißt das für ein Modell, das wir später auf die Allgemeinbevölkerung anwenden wollen?“ → Selektionsbias, hohe Vortestwahrscheinlichkeit. Antwort nur kurz einsammeln, wir kommen in Block 5 darauf zurück.

### Übung 2a: Eigener Prompt (5 min)

**Aufgabe:** Schreiben Sie *selbst* einen Prompt, der den Datensatz herunterlädt und Ihnen einen Überblick gibt. Gerne auf Deutsch.

Daten: `https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data`
Studienseite: `https://archive.ics.uci.edu/dataset/45`

Hilfsfragen (projizieren):
- Woher soll der Agent wissen, was die Spalten bedeuten?
- Was soll er speichern (Plots, Tabellen, Skript)?
- In welcher Sprache und wie ausführlich soll er antworten?

> **Beobachten lassen (während der Agent arbeitet):** „Schauen Sie aufs Terminal: Wann liest er eine Webseite? Wann schreibt er eine Datei? Gibt es eine Fehlermeldung, die er selbst repariert? Das ist die Schleife von der Tafel.“

**Checkpoint-Prompt** (wer nach 3 Minuten keinen eigenen hat):

```
I want to explore this heart disease dataset:
https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data

The study page is here: https://archive.ics.uci.edu/dataset/45

Can you download it, figure out what the columns mean, and give me a sense of what's in the data? Missing values, feature distributions, correlations, and how the target breaks down. Save any useful plots.
```

**Falls der Download blockiert ist:** Datei vom Stick/der Lernplattform in `heart-project` kopieren und im Prompt ersetzen durch: „The data is in ./processed.cleveland.data“.

### Übung 2b: Selbst prüfen (4 min)

**Aufgabe:** Prüfen Sie **drei** Aussagen des Agenten selbst – in der Rohdatei, in einem Plot oder mit einem gezielten Nachfrage-Prompt.

```
Show me the raw first 5 lines of the file, exactly as they are, before any processing.
```

Zum Abgleich:

| Prüfpunkt | Erwarteter Wert |
|---|---|
| Zeilen / Spalten | 303 / 14 |
| Fehlende Werte | `ca`: 4, `thal`: 2 |
| Verteilung `num` | 0: 164, 1: 55, 2: 36, 3: 35, 4: 13 |
| Binär (keine vs. KHK) | 164 vs. 139 |
| Geschlecht | ca. ⅔ männlich |

**Wer schnell ist (optional):**
```
Erkläre mir auf Deutsch, warum Patienten mit asymptomatischem Brustschmerz (cp=4) in diesem Datensatz häufiger erkrankt sind. Wie sicher bist du dir bei dieser Erklärung?
```
→ Diskussionspunkt: Plausible Geschichte vs. belegte Aussage.

---

## Block 3: Ein Vorhersagemodell bauen (20–35 min)

### Mini-Input (3 min)

Nur das Nötigste, um den Agenten sinnvoll zu steuern:
- `num` 0–4 → **binär**: 0 = gesund, 1 = KHK
- **Kreuzvalidierung**: 5-mal auf 4/5 trainieren, auf 1/5 testen → Schätzung für *neue* Patient:innen
- **Sensitivität** (Kranke erkannt) · **Spezifität** (Gesunde erkannt) · **AUC** (0,5 = Münzwurf, 1,0 = perfekt)
- **Feature Importance** ≠ Kausalität

### Übung 3a: Modell-Prompt (6 min)

**Aufgabe:** Schreiben Sie einen Prompt für ein Vorhersagemodell. Bauen Sie *mindestens eine* eigene Vorgabe ein, z. B. eine bestimmte Kennzahl, ein interpretierbares Modell oder eine Erklärung auf Deutsch.

**Checkpoint-Prompt:**

```
Now let's build a model to predict heart disease. Treat it as binary — target 0 means no disease, anything above 0 means disease present.

Handle the missing values, compare a couple of models with cross-validation, and save the best one. Show me feature importance so I know what's driving predictions.
```

**Aufhol-Prompt** (für alle, die Block 2 nicht geschafft haben – in einer frischen Session):

```
Download https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data (column names and coding: https://archive.ics.uci.edu/dataset/45; no header, missing values are "?"). Treat the target "num" as binary (0 = no disease, >0 = disease). Handle missing values inside a scikit-learn pipeline, compare logistic regression and random forest with 5-fold stratified cross-validation (ROC-AUC), save the best model as model.joblib and show feature importance.
```

Zum Abgleich (nach der Übung): ROC-AUC ca. 0,88–0,92, Accuracy ca. 0,80–0,85. Wichtigste Variablen meist `thal`, `ca`, `cp`, `oldpeak`, `thalach`, `exang`. Die logistische Regression schlägt oft die komplexeren Modelle.

### Übung 3b: Kritisch nachfragen (6 min)

**Aufgabe:** Jedes Team wählt **einen** Folgeprompt. Am besten im Raum verteilen (z. B. nach Sitzreihe), damit alle vier vorkommen.

**Reihe 1 – Kennzahlen:**
```
Report sensitivity and specificity for the best model, and show me a ROC curve and a confusion matrix.
```

**Reihe 2 – Data Leakage:**
```
Was the imputation done inside the cross-validation, or before it? Show me the relevant code and explain whether there is any data leakage.
```

**Reihe 3 – Kalibrierung:**
```
How well calibrated is the model? If it says 70% risk, are about 70% of those patients really sick? Show a calibration plot.
```

**Reihe 4 – Klinischer Schwellenwert:**
```
Wir wollen keine Kranken übersehen. Wähle einen Schwellenwert mit Sensitivität ≥ 90 % und zeige, was das für die Spezifität bedeutet.
---

## Block 4: Eine Web-App bauen (35–50 min)

### Mini-Input (1 min)

### Übung 4a: App erstellen lassen (5 min)

```
Now wrap that model in a simple Flask web app. I want a clean page where someone can enter a patient's clinical values and get a heart disease risk prediction. Make it look professional, add a disclaimer that it's not for clinical use.
```

Wenn die App läuft: Browser öffnen → `http://127.0.0.1:5000` (oder den Port, den der Agent nennt).

**Häufige Stolpersteine:**
- Port belegt (macOS: AirPlay) → „Run the app on port 5050“
- Seite lädt nicht → läuft `app.py` noch im Terminal?
- Agent hängt in einer Fehlerschleife → `Esc`, Problem in eigenen Worten beschreiben

> **Während die App gebaut wird (am Beamer):** Den Ablauf als Flussdiagramm zeigen:
>
> ```
> Formular (Browser) → Flask (app.py) → Werte als Tabelle mit denselben Spalten wie im Training
>        ↑                                         ↓
>   Anzeige in %  ←────────── predict_proba ← model.joblib
> ```
>
> „Der häufigste Fehler: Die Spalten im Formular heißen anders oder stehen in anderer Reihenfolge als beim Training. Der Agent findet das meist selbst.“

### Übung 4b: Plausibilitätstest (4 min)

Beide Vignetten eingeben:

| | Patient A | Patient B |
|---|---|---|
| Alter | 45 | 63 |
| Geschlecht | weiblich | männlich |
| Brustschmerz | nicht-anginös | asymptomatisch |
| Ruhe-RR | 120 | 145 |
| Cholesterin | 200 | 280 |
| Nüchtern-BZ > 120 | nein | nein |
| Ruhe-EKG | normal | LVH |
| Max. HF | 175 | 120 |
| Belastungsangina | nein | ja |
| ST-Senkung | 0,0 | 2,5 |
| ST-Steigung | aufsteigend | flach |
| Gefäße (ca) | 0 | 2 |
| Thallium | normal | reversibler Defekt |

Erwartung: A niedriges, B hohes Risiko.

**Dann:** Alter 250 oder Blutdruck 0 eingeben. Was passiert?

### Übung 4c: Verbessern (4 min)

Einen Folgeprompt auswählen:

```
Add input validation with physiologically plausible ranges, and show a clear error message in German if a value is out of range.
```

```
Übersetze die gesamte Oberfläche ins Deutsche und erkläre bei jedem Feld in einem kurzen Hilfetext, was gemeint ist.
```

```
Below the prediction, show which 3 features pushed this specific patient's risk up or down the most.
```

```
Show the prediction as a risk category (low / intermediate / high) with the cut-offs explained, in addition to the percentage.
```

## Block 5: Reflexion und Abschluss (50–60 min)

### Diskussion (6 min)

Drei Fragen, jeweils 2–3 Wortmeldungen:

1. **Wie viel Code haben Sie geschrieben – und wie viel davon gelesen?** Wie sicher sind Sie, dass er stimmt?
2. **Wo lag der Agent falsch oder hat etwas Fragwürdiges behauptet?** (Rückbezug auf Block 2b)
3. **Würden Sie diese App bei einer echten Patientin einsetzen?** Warum nicht? (Rückbezug: Koronarangiographie-Kollektiv aus Block 2)

### Kernbotschaften (3 min)

- **Vibe Coding senkt die Einstiegshürde enorm.** Sie haben in einer Stunde von null eine funktionierende Prototyp-App gebaut.
- **Ein Prototyp ist kein Medizinprodukt.** Software, die Diagnose- oder Therapieentscheidungen unterstützt, fällt in der EU unter die **MDR** und ist in der Regel zulassungspflichtig; KI-Systeme in diesem Bereich sind nach dem **EU AI Act** Hochrisiko-Systeme.
- **Datenschutz:** Wir haben öffentliche, anonymisierte Daten verwendet. Echte Patientendaten gehören nicht ohne Weiteres in ein externes LLM (DSGVO, Schweigepflicht).
- **Ihre ärztliche Kompetenz** liegt im Fragen, Prüfen und Einordnen: Population, Bias, Kennzahlen, klinische Plausibilität. Das nimmt Ihnen kein Agent ab.

Sinnvolle Einsatzfelder im Studium: Datenexploration für die Doktorarbeit (mit Statistik-Beratung!), Abbildungen für Poster, kleine Lernwerkzeuge, Prototypen für Gespräche mit Informatiker:innen.

### Hausaufgabe (1 min)

```
The UCI heart disease collection also contains data from Hungary, Switzerland and Long Beach (processed.hungarian.data, processed.switzerland.data, processed.va.data in the same folder). Test our saved model on these datasets without retraining and compare the performance to the Cleveland cross-validation results. Explain any differences.
```

→ **Externe Validierung:** Wie gut überträgt sich das Modell auf andere Kliniken? Bitte nächste Woche ein Ergebnis mitbringen: Wie hoch ist die AUC in der Schweiz?

---

## Anhang – Puffer und Notfälle

**Wenn mehr Zeit bleibt:**
- Prompting-Experiment: Denselben Modell-Prompt einmal minimal („make a model“) und einmal ausführlich stellen (neue Session). Ergebnisse vergleichen → Regel 1 „Kontext schlägt Kürze“ erleben.
- „Wie sicher bist du dir? Was könnte an diesem Ergebnis falsch sein?“ auf eine beliebige Aussage des Agenten anwenden.

**Wenn die Technik bei vielen streikt:**
- Lehrperson arbeitet am Beamer, die Studierenden **diktieren** die Prompts. Pro Block eine Person bestimmen, die formuliert, die Gruppe darf nachschärfen. So schreibt trotzdem jede:r gedanklich mit.
- Backup-Screenshots aus der Vorbereitung zeigen, wenn der Agent live zu lange braucht.

**Troubleshooting (Kurzfassung):**

| Problem | Lösung |
|---|---|
| Authentifizierungsfehler | `~/.local/share/opencode/auth.json` prüfen (Anführungszeichen, Kommas, Leerzeichen am Schlüssel) |
| `python` nicht gefunden | „Use python3 and a virtual environment“ |
| Pakete lassen sich nicht installieren | Agent eine virtuelle Umgebung anlegen lassen (`python3 -m venv .venv`) |
| Download blockiert | Lokale Datei verwenden, Prompt anpassen |
| Agent hängt in Schleife | `Esc`, Problem in eigenen Worten beschreiben |
| Port belegt | „Run the app on port 5050“ |
| Session verloren | Aufhol-Prompt aus Block 3 in neuer Session |
