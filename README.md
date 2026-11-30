Vanish — Wie es funktioniert 🚀
Einführung 🔰

Vanish ist ein leichtgewichtiges Windows-Dienstprogramm, das mit einem einzigen Klick eine Reihe von Anti-Forensik- und Datenschutz-Bereinigungs-Operationen durchführt. Kurz gesagt:

🗑️ Bereinigt Systemprotokolle, Caches, temporäre Dateien, Verlaufseinträge und Ereignisse, die Benutzeraktivitäten verraten könnten;
🌀 Verrauscht Festplatte und Registry, indem zufällige Spuren wieder eingefügt werden, um Löschungen zu verschleiern;
🕒 Manipuliert Zeitstempel: Es dreht die Uhr zurück, führt seine Operationen aus und stellt dann die ursprüngliche Zeit wieder her, sodass neu erstellte Artefakte inkonsistente Daten tragen;
Präsentiert alles über eine minimale GUI mit zwei Schaltflächen (Start ▶️ & Exit ❌) und einem 📊 Fortschrittsbalken, der den Gesamtfortschritt anzeigt.

⚠️ Dieses Projekt dient ausschließlich Forschungs- und Bildungszwecken.
Die Ausführung von Vanish auf Systemen, die Ihnen nicht gehören, ohne ausdrückliche Zustimmung kann gegen Gesetze oder ethische Richtlinien verstoßen.

1 · Start & GUI 🖥️
Phase	Details
wWinMain	Registriert die Fensterklasse, erstellt ein rahmenloses, halbtransparentes Fenster (WS_POPUP + layered) mit einer Größe von 350 × 450 px und zentriert es anschließend.
Zeichnen	Innerhalb von WM_PAINT zeichnet es einen vertikalen Grau→Schwarz-Verlauf und zwei handgezeichnete benutzerdefinierte Schaltflächen (Start, Exit) mithilfe von AlphaBlend.
Hit-Test	In WM_NCHITTEST entscheidet der Code, ob sich der Cursor über einer Schaltfläche (HTCLIENT) oder anderswo (Fenster verschieben) befindet.
Hover	In WM_MOUSEMOVE werden die hover-Flags der Schaltflächen aktualisiert, um die Farbe beim Überfahren zu ändern.
Aktionen	Start ▶️ startet die Bereinigungssequenz; Exit ❌ sendet PostQuitMessage(0).

UI-Hinweis: Die Schaltflächen sind GDI-Sprites, keine echten BUTTON-Steuerelemente; es sind keine *.rc-Ressourcen erforderlich.

2 · „Start“-Sequenz (Bereinigung & Evasion) 🧹

Der Fortschrittsbalken (PBS_SMOOTH) wird in ShowProgressBar() erstellt und in 10-Prozent-Schritten aktualisiert. Nachfolgend der Ablaufplan direkt aus SS.cpp:

🔢	%	Aufgerufene Funktionen	Was sie tun
1️⃣	10	changeSystemTime	Speichert das aktuelle Datum/die aktuelle Uhrzeit → setzt einen zufälligen Zeitstempel (2015–heute).
2️⃣	20	discordcache, cleandns, windef	Beendet Discord, leert dessen Cache & Local Storage; leert den DNS-Cache; löscht Windows-Defender-Protokolle.
3️⃣	40	cleanevtx, cleanregedit, cleancron, amcache	Bereinigt Ereignisprotokolle, Explorer-MRU und Browserverlauf; plant den Austausch von Amcache.hve.
4️⃣	60	cleanhistory, cleanvarious, DPSClean, RestartSvc, CleanMemory	Entfernt PowerShell- & RecentDocs-Verlauf sowie Absturzabbilder, leert %Temp%; startet Telemetriedienste neu; löscht 100 MB RAM.
5️⃣	70	Journal, filestemp, Shadows, DeleteBam, Prefetch	Setzt das USN-Journal zurück, erstellt/löscht 30 zufällige .tmp-Dateien, löscht Shadow Copies & Prefetch, leert den BAM-Schlüssel.
6️⃣	80	—	(Pufferschritt; erhöht nur den Prozentsatz).
7️⃣	90	rsttime	Stellt das in Schritt 1️⃣ gespeicherte ursprüngliche Datum/die ursprüngliche Uhrzeit wieder her.
8️⃣	100	POPJournal, Events, security	Füllt USN & Temp erneut mit Rauschen, überschreibt Ereignisprotokolle mit 10 000 Einträgen, startet 10 000 minimierte taskhostw.exe als Rauschen.
✔️	Ende	HideProgressBar, PostQuitMessage(0)	Blendet den Balken aus → Anwendung wird beendet.

Warum diese Reihenfolge?
• Die Uhr wird vor dem Erzeugen von Artefakten verstellt → Zeitstempel werden inkonsistent.
• Daten werden zuerst gelöscht und dann mit zufälligem „Rauschen“ überschrieben.
• Die Uhr wird nach der Bereinigung wiederhergestellt, um offensichtliche Spuren zu vermeiden.

3 · Wichtige Dateien 📂
Datei	Rolle	Hinweis
SS.cpp	Einstiegspunkt + GUI + Orchestrierung aller Schritte.	
funzioni.h	Toolbox mit ~40 Bereinigungs-, Spoofing- und Rausch-Routinen.	
classi.h	menu-Struct und WriteCallBack (derzeit ungenutzt).	
4 · Anforderungen ⚙️
Element	Warum?
PowerShell 7	Bietet Multithreading und skriptgesteuerte Aufgaben.
Erhöhte Rechte 🔒	Erforderlich, um Registry-Schlüssel unter HKEY_LOCAL_MACHINE\\SYSTEM\\CurrentControlSet\\Services\\bam\\State\\UserSettings\\… zu bearbeiten.
5 · Schneller Build 🛠️
bash
vcpkg install --triplet x64-windows
cl /std:c++17 /EHsc SS.cpp user32.lib gdi32.lib comctl32.lib msimg32.lib dwmapi.lib
