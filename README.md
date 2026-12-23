# hamterm-Protokoll

Offene Beschreibung des hamterm-Modus: die Erweiterungen, die zwei Stationen mit dem Packet-Radio-Programm [hamterm](https://github.com/OE2WAO/hamterm) untereinander nutzen (Blöcke, Chat und Dateien gleichzeitig, gepackter Chat, Signatur, Notfall-Verschlüsselung).

## Kompression ist keine Verschlüsselung

Gepackter Chat (Verfahren **hzc1**) verwendet ein festes, für alle Stationen gleiches Wörterbuch und feste Codetabellen. Es gibt keinen Schlüssel, kein Geheimnis und keine Daten je Verbindung. Jede Station, die eine Verbindung mithört, kann den Text mit den Angaben hier vollständig wiederherstellen; der Monitor von hamterm zeigt ihn für eigene und fremde Verbindungen im Klartext. Dateien werden mit Standard-Deflate (RFC 1951) gepackt. Die Signatur hängt nur ein Prüfzeichen an, der Inhalt bleibt lesbar.

Inhalte verbirgt allein die Notfall-Verschlüsselung. Sie ist in hamterm getrennt freizuschalten (mit Rechtshinweis) und hier ebenfalls vollständig beschrieben.

## Wozu Notfall-Verschlüsselung?

Im Amateurfunk dürfen Aussendungen grundsätzlich nicht verschlüsselt werden; daran ändert hamterm nichts. Im Not- und Katastrophenfall kann es aber nötig sein, Patientendaten, Personenlisten oder Lagemeldungen mit personenbezogenen Angaben zu übermitteln. Dann kann der Datenschutz verlangen, dass diese Inhalte nicht für jeden lesbar sind. Für genau diesen Fall gibt es die Notfall-Verschlüsselung (in hamterm „Inhaltsschutz“): ab Werk aus, erst nach Bestätigung eines Rechtshinweises freigeschaltet und hier offen beschrieben. Ob und wann sie zulässig ist, regeln die Bestimmungen des jeweiligen Landes; die Verantwortung liegt bei der sendenden Station.

*English:* In amateur radio, transmissions must generally not be encrypted; hamterm does not change that. In an emergency or disaster, however, patient data, lists of persons or situation reports with personal details may have to be transmitted, and data protection can then require that these contents are not readable by everyone. Emergency encryption (in hamterm "content protection") exists for exactly this case: off by default, only enabled after a legal notice has been confirmed, and described openly here. Whether and when it is permitted is governed by the rules of each country; the responsibility lies with the transmitting station.

## Inhalt

| Datei | Inhalt |
|---|---|
| [`hamterm.md`](hamterm.md) | Protokollbeschreibung, bytegenau. Gepackter Chat: Abschnitt 8 (Verfahren, Verlauf, Codetabellen vollständig, Mitlesen) |
| [`woerterbuch/v1.txt`](woerterbuch/v1.txt) | Wörterbuch v1 (29 863 Byte, UTF-8, Zeilenende CR), SHA-256 `af191f2f25857d72e46997742b52a5b5d177f0bc1685c9ac37f3cbd293138be4` |
| [`referenz/hzc.rs`](referenz/hzc.rs) | Referenz-Umsetzung des Codecs hzc1 (Packen und Entpacken, Ableitung der Tabellen) |
| [`referenz/zchat.rs`](referenz/zchat.rs) | Verlauf je Richtung, Neuvorladen (RESET), Prüfung der eingefrorenen Tabellen |
| [`referenz/monitor_chat.rs`](referenz/monitor_chat.rs) | Mitlesen aus beobachteten Frames, wie im Monitor von hamterm |

Pfadangaben in `hamterm.md` (`crates/hamterm-app/…`) beziehen sich auf das Repository von hamterm; die Referenzdateien sind Auszüge daraus (Rust, nicht eigenständig übersetzbar). Für eine eigene Umsetzung genügen `hamterm.md` und das Wörterbuch.

Stand: hamterm 0.9.5. Entwickelt von OE2WAO Mike. Lizenz: GPL-3.0 (siehe `LICENSE`).
