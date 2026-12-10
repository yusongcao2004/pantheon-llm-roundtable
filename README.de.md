# Pantheon

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch

Ein Theater aus LLMs. In einer Telegram-Gruppe wird eine Frage gestellt; mehrere Modelle diskutieren sie über ein paar Runden, dann fasst eine neutrale Stimme zusammen, wo sie sich einig waren und wo nicht.

Pantheon lässt GPT, DeepSeek, Doubao und Gemini als getrennte Teilnehmer im selben Chat laufen. Statt ein Modell zu fragen und seiner Antwort zu vertrauen, bekommt man eine kurze, strukturierte Debatte und eine Synthese, die Meinungsverschiedenheiten ausdrücklich benennt.

## Screenshots

Eine Diskussion in einer echten Telegram-Gruppe (die Demo ist auf Chinesisch):

| Start | Die Modelle melden sich | Synthese + Statistik |
|---|---|---|
| ![discussion start](screenshots/01_discussion_start.png) | ![four models](screenshots/02_four_models.png) | ![synthesis and stats](screenshots/03_synthesis_stats.png) |

## Wie eine Runde abläuft

- Den Bot in einer Gruppe ansprechen und ihm ein Thema geben.
- Das angesprochene Modell spricht zuerst, danach antworten die anderen der Reihe nach.
- Die Diskussion läuft über eine begrenzte Zahl von Runden (absichtlich klein gehalten, Kosten und Signal nehmen beide schnell ab).
- Ein Zusammenfasser erstellt eine neutrale Synthese: den Konsens, die offenen Meinungsverschiedenheiten und die Grenze zwischen dem, was tatsächlich belegt, und dem, was nur behauptet wurde.
- Am Ende werden pro Diskussion Token- und Cache-Statistiken ausgegeben.

## Designnotizen

- **Provider-Adapter.** GPT, DeepSeek und Doubao laufen alle über einen OpenAI-kompatiblen Adapter (sie teilen sich dieses Request-Format über `base_url`); Gemini hat einen eigenen Adapter. Einen Provider hinzuzufügen heißt, einen kleinen Adapter zu schreiben, ohne die Diskussionslogik anzufassen.
- **Gegen Anbiederung.** Modelle neigen dazu, dem zuzustimmen, der zuletzt gesprochen hat. Pantheon drängt die Teilnehmer, echte Meinungsverschiedenheiten zu äußern, statt sich anzuschließen, damit die Debatte nützlich bleibt.
- **Neutrale Synthese.** Die Zusammenfassung ist per Prompt darauf festgelegt, neutral zu bleiben und Konsens von offenen Fragen zu trennen, mit ehrlichen Hinweisen darauf, was sie schließen kann und was nicht.
- **Begrenzt und kostenbewusst.** Die Rundenzahl ist gedeckelt und die Prompts sind knapp; Token- und Cache-Verbrauch werden pro Diskussion erfasst.

## Einrichtung

Benötigt Python 3.11+.

```bash
pip install -e .
```

Konfiguration und Secrets kommen aus Umgebungsvariablen / einer lokalen `.env` (ein Telegram-Bot-Token und ein API-Key pro aktiviertem Provider) sowie aus einer YAML-Konfiguration für die Teilnehmerbesetzung. Die genauen Schlüssel stehen in `.env.example` und in der Konfigurationsdatei. Nichts ist fest im Code hinterlegt.

```bash
python -m pantheon
```

## Status und Grenzen

Alpha, und persönlich. Die Synthese wird von einem Modell erzeugt; sie ist eine lesbare Zusammenfassung einer Debatte, keine maßgebliche Antwort, und sie übernimmt die Verzerrungen und Fehler der zugrunde liegenden Modelle. Es geht darum, Meinungsverschiedenheiten zwischen Modellen sichtbar zu machen, nicht darum, eine einzige Quelle der Wahrheit zu liefern.

## Lizenz

MIT.
