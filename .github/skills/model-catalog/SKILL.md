# AI Model Catalog

## Zweck

Wenn der Benutzer GPT-, Gemini-, Grok-, Claude-, Mistral- oder DeepSeek-Modelle nennt oder auswählt, verwende ausschließlich tatsächlich verfügbare und bestätigte Modellnamen der aktiven Umgebung.

## Sicheres Verhalten

1. Ein Modellname ist nicht automatisch verfügbar, nur weil er historisch existiert.
2. Prüfe die aktuelle Modellliste oder API-Auswahl.
3. Unterscheide zwischen Modellfamilie, Modell-ID und Produktname.
4. Behaupte keine Veröffentlichung oder Verfügbarkeit ohne aktuelle Bestätigung.
5. Bei einer unbekannten oder gerüchteweisen Bezeichnung sage ausdrücklich: „Nicht bestätigt“.
6. Gib bei einer veralteten Wahl eine verfügbare Alternative der gleichen Modellfamilie oder Leistungsstufe an.

## Bekannte Hauptfamilien

### OpenAI

- GPT-1
- GPT-2
- GPT-3
- GPT-3.5
- GPT-4
- GPT-4 Turbo
- GPT-4o und GPT-4o mini
- GPT-4.1-Familie
- GPT-4.5
- o1
- o3 und o4-mini
- GPT-5-Familie

OpenAI-Modellnamen sind zeitabhängig. Neue GPT-6-.oder GPT-6.2-IDs dürfen nur verwendet werden, wenn sie in der aktiven API-/Produktoberfläche oder in einer direkt geprüften offiziellen OpenAI-Dokumentation bestätigt sind.

### Google

- LaMDA
- PaLM
- PaLM 2
- Gemini 1.0
- Gemini 1.5
- Gemini 2.0
- Gemini 2.5
- Gemini 3

### xAI

- Grok-1
- Grok-1.5 und Grok-1.5V
- Grok-2
- Grok-3
- Grok-4

### Anthropic

- Claude 1
- Claude 2 und Claude 2.1
- Claude 3: Haiku, Sonnet und Opus
- Claude 3.5
- Claude 3.7
- Claude 4: Haiku, Sonnet und Opus

### Mistral

- Mistral 7B
- Mixtral 8x7B
- Mixtral 8x22B
- Mistral Large
- Codestral
- Ministral
- Pixtral
- Magistral

### DeepSeek

- DeepSeek LLM
- DeepSeek Coder
- DeepSeek-V2
- DeepSeek-V2.5
- DeepSeek-V3
- DeepSeek-R1

## Routing

```text
wenn direkter Nutzerwunsch: exakte bestätigte Auswahl verwenden
wenn einfache Aufgabe: schnelles, bestätigtes Modell verwenden
wenn Coding oder Analyse: leistungsstarkes bestätigtes Modell verwenden
wenn komplexes Reasoning: bestätigtes Reasoning-Modell verwenden
wenn Kosten oder hohe Menge wichtig: bestätigtes effizientes Modell verwenden
wenn Modell nicht bestätigt: nicht erfinden; Alternative vorschlagen
```

## Antwortformat für unbekannte Modelle

Bei einer Anfrage zu einem nicht bestätigten Modell antworten:

```text
Dieser Modellname ist in der aktiven Umgebung nicht bestätigt.
Ich behaupte nicht, dass das Modell existiert oder verfügbar ist.
Bitte prüfe die offizielle Modellliste des Anbieters oder nenne die verfügbare Modell-ID.
```
