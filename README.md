# hamterm-Protokoll

Offene Beschreibung des hamterm-Modus: die Erweiterungen, die zwei Stationen mit dem Packet-Radio-Programm [hamterm](https://github.com/OE2WAO/hamterm) untereinander nutzen (Blöcke, Chat und Dateien gleichzeitig, gepackter Chat, Signatur, Notfall-Verschlüsselung).

## Kompression ist keine Verschlüsselung

Gepackter Chat (Verfahren **hzc1**) verwendet ein festes, für alle Stationen gleiches Wörterbuch und feste Codetabellen. Es gibt keinen Schlüssel, kein Geheimnis und keine Daten je Verbindung. Jede Station, die eine Verbindung mithört, kann den Text mit den Angaben hier vollständig wiederherstellen; der Monitor von hamterm zeigt ihn für eigene und fremde Verbindungen im Klartext. Dateien werden mit Standard-Deflate (RFC 1951) gepackt. Die Signatur hängt nur ein Prüfzeichen an, der Inhalt bleibt lesbar.

Inhalte verbirgt allein die Notfall-Verschlüsselung. Sie ist in hamterm getrennt freizuschalten (mit Rechtshinweis) und hier ebenfalls vollständig beschrieben.

## Inhalt

| Datei | Inhalt |
|---|---|
| [`hamterm.md`](hamterm.md) | Protokollbeschreibung, bytegenau. Gepackter Chat: Abschnitt 8 (Verfahren, Verlauf, Codetabellen vollständig, Mitlesen) |
| [`woerterbuch/v1.txt`](woerterbuch/v1.txt) | Wörterbuch v1 (29 863 Byte, UTF-8, Zeilenende CR), SHA-256 `af191f2f25857d72e46997742b52a5b5d177f0bc1685c9ac37f3cbd293138be4` |
| [`referenz/hzc.rs`](referenz/hzc.rs) | Referenz-Umsetzung des Codecs hzc1 (Packen und Entpacken, Ableitung der Tabellen) |
| [`referenz/zchat.rs`](referenz/zchat.rs) | Verlauf je Richtung, Neuvorladen (RESET), Prüfung der eingefrorenen Tabellen |
| [`referenz/monitor_chat.rs`](referenz/monitor_chat.rs) | Mitlesen aus beobachteten Frames, wie im Monitor von hamterm |

Pfadangaben in `hamterm.md` (`crates/hamterm-app/…`) beziehen sich auf das Repository von hamterm; die Referenzdateien sind Auszüge daraus (Rust, nicht eigenständig übersetzbar). Für eine eigene Umsetzung genügen `hamterm.md` und das Wörterbuch.

Stand: hamterm 0.6.1. Entwickelt von OE2WAO Mike. Lizenz: GPL-3.0 (siehe `LICENSE`).
