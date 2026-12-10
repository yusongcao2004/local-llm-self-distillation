# local-llm-self-distillation

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch

Notizen dazu, wie ich ein kleines Sprachmodell auf einem Laptop feintune, damit es Antworten in meinem eigenen Schreibstil entwirft, und warum ich es nur nutzen würde, wenn die andere Person weiß, dass sie mit einem Bot spricht.

Dieses Repository ist ein Write-up, kein lauffähiges Projekt. Hier gibt es keinen Code, keine Daten und keine Modellgewichte — der Trainingskorpus besteht aus privaten persönlichen Nachrichten und bleibt auf dem Rechner, von dem er stammt. Was ich teilen kann, ist die Methode und die technische Abwägung drumherum.

## Die Idee

„Self-Distillation“ bedeutet hier, dass Lehrer und Schüler dieselbe Person sind: Ich feintune ein kleines Modell auf meinen eigenen früheren Antworten, damit es annähernd so antworten kann, wie ich es in einem vertrauten, lockeren Gespräch tun würde. Das Ziel war eng gefasst: eine Antwort in meinem Ton entwerfen, wenn ich nicht schnell auf eine Nachricht reagieren kann. Es sollte nie ein allgemeiner Chatbot werden.

Zwei Einschränkungen haben alles bestimmt:

- **Nur auf dem Gerät.** Die Daten sind privater Chatverlauf, deshalb verlassen sie nie den lokalen Rechner. Kein Training in der Cloud, kein Weiterreichen der Daten an ein externes LLM zum Bereinigen. Alles läuft auf Apple silicon mit 16 GB Unified Memory.
- **Transparente Offenlegung.** Wenn eine generierte Antwort tatsächlich verschickt wird, erfährt der Empfänger, dass sie bot-unterstützt ist. Ein Modell, das einen gut genug imitiert, um nützlich zu sein, ist auch gut genug, um jemanden zu täuschen; die Offenlegung ist die Grenze, die ich nicht überschreiten wollte.

## Was hier drin ist

- [METHODOLOGY.md](METHODOLOGY.md) — die Pipeline (Korpusvorbereitung, PII-Bereinigung, Formatierung, Training, Inferenz), auf konzeptioneller Ebene beschrieben.

## Grenzen

- **Stil, nicht Wissen.** Es lernt Rhythmus, Register und Formulierungsgewohnheiten. Fakten aus meinem Leben kennt es nicht und erfindet sie selbstbewusst.
- **Wenige Daten overfitten schnell.** Ein paar Monate Chat aus einer einzigen Beziehung sind ein winziger Korpus. Das Modell begann sehr früh zu overfitten, und die Lösung sind mehr Daten, nicht mehr Schritte (siehe Methodik).
- **Imitation schneidet in beide Richtungen.** Dieselbe Technik, die eine freundliche Antwort entwirft, kann sich als jemand anderes ausgeben. Genau deshalb ist die Offenlegung nicht verhandelbar und genau deshalb werden Daten und Gewichte nicht veröffentlicht.

## Warum das überhaupt aufschreiben

Weil der interessante Teil nicht „ein Modell feintunen“ ist — das ist ein Befehl. Interessant sind die Entscheidungen drumherum: private Daten lokal halten, sie bereinigen, ohne das Signal zu zerstören, Overfitting bemerken, statt dem letzten Checkpoint zu vertrauen, und nüchtern bleiben, wofür ein Modell zur Stilimitation genutzt werden sollte und wofür nicht.

## License

MIT — siehe [LICENSE](LICENSE). Das sind Notizen; sie dürfen frei wiederverwendet oder angepasst werden.
