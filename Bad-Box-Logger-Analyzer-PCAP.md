Welcome to the BadBox-Logger-Analyzer wiki!

Wenn Sie eine FritzBox oder ein Telekom Router besitzen.

Speedport-Router: So zeichnen Sie den Datenverkehr auf
Auch Router der Speedport-Serie haben einen sogenannten Capture-Modus: Damit können Sie den Datenverkehr im Heimnetz mitschneiden. 

<img width="1156" height="259" alt="Speedbox Logger" src="https://github.com/user-attachments/assets/379a125c-00f5-4024-97f9-fb78b172f218" />


Wenn Sie wirklich ganz genau wissen wollen, was im Heimnetz passiert, können Sie den Datenverkehr am Router aufzeichnen. Da über ihn alle Daten zum und vom Internet laufen, können Sie auf diese Weise feststellen, ob bestimmte Rechner und Programme unerlaubt Kontakt nach außen aufnehmen oder ob von dort ungewollt Daten ins Heimnetz kommen.
Neben der Fritzbox bieten zum Beispiel auch die Speedport-Router der Telekom die Möglichkeit, den Datenverkehr aufzuzeichnen. Mit einem passenden Tool wie Wireshark können sie diese Aufzeichnungen dann auswerten.

So aktivieren Sie den Mitschnitt-Modus beim Speedport: Melden Sie sich im Browser-Menü des Speedport an. Auf der Anmeldeseite geben Sie das Gerätepasswort ein und landen auf der Startseite des Menüs. Anschließend öffnen Sie im Browser, mit dem Sie das Router-Menü geöffnet haben einen weiteren Tab. Dort geben Sie die interne IP-Adresse des Routers gefolgt von /html/capture.html ein. Hat Ihr Router die interne IP-Adresse 192.168.2.1 lautet die Adresse also 192.168.2.1/html/capture.html.


Kein Zugriff auf Speedport !
Auf der Seite, die sich nun öffnet, wählen Sie unter „Capture Type“ die Schnittstelle aus, deren Datenverkehr Sie mitschneiden wollen – zum Beispiel DSL oder einen der vier LAN-Ports des Speedport. Den Mitschnitt starten Sie mit „Start Capture“. Der Router speichert ihn in einer Datei mit der Endung .cap. Die können Sie benennen und speichern, wie und wo Sie wollen. Den Mitschnitt beenden Sie mit „Stop Capture“. Die CAP-Datei lässt sich nun mit Wireshark  oder BadBox Logger Analyse Programm öffnen. 
Speedport.ip: so klappt das Login mit Telekom-Router
Die Telekom setzt auf Speedport-Router, entsprechend tippen Sie einfach “speedport.ip” oder “https://speedport.ip” in die Browser-Zeile. Wenn das nicht funktioniert, klappt gewöhnlich “https://192.168.2.1” oder bei Funkroutern “https://192.168.1.1”. Das Passwort für die jetzt erscheinende Anmeldeseite sollten Sie auf der Rückseite des Routers finden.
Die Telekom bietet mit der [DSL-Hilfe-App für iOS und Android](https://www.pcwelt.de/article/1152487/192-168-1-1-so-klappt-das-router-login.html) eine Unterstützung, wenn keine der Eingaben in den Browser funktionieren will. 


Beim Speedport Smart 4 (sowie dem baugleichen Smart 4 Plus und Smart 4R) hat die Telekom die klassische, versteckte Capture-Funktion über /html/capture.html in der aktuellen Firmware vollständig entfernt. Die Hardware-Plattform dieser modernen Wi-Fi 6 Generation basiert auf einem komplett anderen Betriebssystem als ältere Speedport-Modelle. [[1](https://www.telekom.de/shop/wlan-und-router/telekom/speedport-smart-4/speedport), [2](https://www.youtube.com/watch?v=_v0knP6dafk&t=51), [3](https://telekomhilft.telekom.de/conversations/festnetz-internet/speedport-smart-4-status-traffic-informationen-auslesen/6688ed4a4ae73561da853695)]
Sie können mit diesem Gerät keinen direkten Paketmitschnitt mehr über das Webinterface starten.
Alternative Wege für den Wireshark-Mitschnitt
Wenn Sie den Datenverkehr für eine Fehleranalyse im Heimnetzwerk als .pcap abspeichern möchten, müssen Sie auf alternative Methoden ausweichen:
•	PC direkt mitschneiden: Möchten Sie nur den Datenverkehr eines bestimmten Computers analysieren, installieren Sie [Wireshark](https://www.wireshark.org/) direkt auf diesem PC. Wählen Sie beim Start die dortige Netzwerkkarte (LAN oder WLAN) aus. Das Tool schneidet alle Pakete mit, die diesen PC verlassen oder dort ankommen. [[1](https://www.pcwelt.de/article/1137464/so-entlarven-sie-wlan-schnueffler.html), [2](https://www.elektro.net/116987/paketmitschnitt-in-der-praxis/)]
•	Ein zweites Gerät als "Sniffer" dazwischenschalten: Wenn Sie den Datenverkehr von Geräten analysieren wollen, auf denen man keine Software installieren kann (z. B. Smart-TVs, IoT-Geräte oder Spielekonsolen), benötigen Sie zusätzliche Hardware:
o	Managed Switch (Port-Spanning): Verbinden Sie den Speedport mit einem kleinen, konfigurierbaren Netzwerk-Switch, der Port Mirroring (Spiegelung) beherrscht. Schließen Sie das Zielgerät und Ihren Analyse-PC an den Switch an. Der Switch spiegelt den gesamten Datenverkehr des Zielgeräts auf den Port Ihres PCs, wo Wireshark den Traffic mitschneidet.
o	FRITZ!Box als Client: Falls Sie noch eine alte FRITZ!Box herumliegen haben, können Sie diese als IP-Client hinter den Speedport hängen. Die FRITZ!Box besitzt unter fritz.box/html/capture.html nach wie vor eine voll funktionsfähige Paketmitschnitt-Funktion. [[1](https://www.connect-living.de/ratgeber/wireshark-anleitung-deutsch-netzwerk-analysieren-tipps-3051396.html)]


Genau so funktioniert es! Wenn Sie Wireshark auf Ihrem PC starten, sehen Sie direkt eine Liste aller verfügbaren Netzwerkkarten.
Schnellanleitung für den PC-Mitschnitt
1.	Schnittstelle wählen: Doppelklicken Sie auf Ihre aktive Verbindung (z. B. Ethernet für LAN oder Wi-Fi für WLAN). Die Aufzeichnung startet sofort.
2.	Filter nutzen: Da ein PC sehr viele Hintergrunddaten sendet, nutzen Sie oben die Filterzeile (z. B. ip.addr == 192.168.2.X für ein bestimmtes Gerät oder http, um nur Web-Traffic zu sehen).
3.	Abspeichern: Klicken Sie oben links auf das rote Quadrat (Stop) und danach auf Datei > Speichern unter..., um den Mitschnitt als .pcapng oder .pcap zu sichern.

Um mehrere Filter gleichzeitig in der Wireshark-Filterzeile zu nutzen, verknüpfen Sie die Befehle mit logischen Operatoren. Sie können dafür entweder Wörter (and, or, not) oder Symbole (&&, ||, !) verwenden.
Hier sind die wichtigsten Kombinationen für Ihre Analyse:
1. Filter kombinieren (UND / ODER)
•	UND-Verknüpfung (and oder &&) – Beide Bedingungen müssen erfüllt sein:
o	ip.addr == 192.168.2.50 and tcp
o	(Zeigt nur den TCP-Datenverkehr dieses spezifischen PCs)
•	ODER-Verknüpfung (or oder ||) – Mindestens eine Bedingung muss erfüllt sein:
o	ip.addr == 192.168.2.50 or ip.addr == 192.168.2.60
o	(Zeigt den Datenverkehr von PC A ODER PC B – ideal, um die Kommunikation zwischen zwei bestimmten Geräten zu sehen)
2. Datenverkehr ausschließen (NICHT)
•	Ausschluss-Filter (not oder !) – Blendet störende Standard-Protokolle aus:
o	ip.addr == 192.168.2.50 and not dns and not arp
o	(Filtert den PC, bläst aber das "Hintergrundrauschen" von DNS-Abfragen und ARP-Suchen heraus)
3. Komplexe Filter mit Klammern setzen
Wenn Sie Filter mischen, nutzen Sie Klammern wie in der Mathematik, um die Reihenfolge festzulegen:
•	(ip.addr == 192.168.2.50 and tcp.port == 443) or udp
•	(Zeigt verschlüsselten HTTPS-Verkehr von diesem PC ODER jeglichen UDP-Verkehr im Netz)
Praktische Beispiele für die Praxis:
•	Nur Web-Traffic des PCs: ip.addr == 192.168.2.50 and (http or tls)
•	Nach einer bestimmten IP außerhalb des Heimnetzes suchen: ip.src == 192.168.2.50 and ip.dst == 8.8.8.8 (Verkehr vom PC zum Google-DNS)
Tipp: Wenn die Filterzeile beim Tippen grün wird, ist die Syntax korrekt. Wird sie rot, stimmt ein Operator oder eine Klammer nicht.
Wenn Sie eine Warnung erhalten haben (z. B. von der Telekom), dass sich ein mit BadBox-Malware infiziertes Gerät (meist günstige Android-TV-Boxen, Tablets oder Smarthome-Geräte) in Ihrem Netzwerk befindet, gibt es nicht den einen perfekten Filter, sondern eine Kombination aus drei Filtern, um die Box aufzuspüren. [[1](https://www.reddit.com/r/de_EDV/comments/1pk23pg/mail_telekom_schadsoftware_badbox/), [2](https://www.telekom.de/hilfe/internet-telefonie/sicherheit/badbox), [3](https://www.securityweek.com/first-malware-built-specifically-for-car-head-units-fuels-botnet/)]
Da BadBox-Geräte im Hintergrund als Werbe-Botnets, Proxy-Server oder für DNS-Tunneling missbraucht werden, erzeugen sie sehr spezifischen Datenmüll. [[1](https://yashpawar1199.medium.com/wireshark-filters-for-threat-detection-medium-writeup-43fd4e452ec0), [2](https://www.securityweek.com/first-malware-built-specifically-for-car-head-units-fuels-botnet/), [3](https://www.fbi.gov/investigate/cyber/alerts/2025/home-internet-connected-devices-facilitate-criminal-activity), [4](https://www.reddit.com/r/de_EDV/comments/1pk23pg/mail_telekom_schadsoftware_badbox/)]
Nutzen Sie in Wireshark diese Filter nacheinander:
1. Der DNS-Filter (Um die IP-Adresse der BadBox zu finden)
BadBox-Geräte versuchen ununterbrochen, Verbindung zu ihren "Command & Control"-Servern (C2) im Internet aufzubauen. Sie senden dafür massenhaft DNS-Anfragen für ungewöhnliche Domains. [[1](https://www.humansecurity.com/learn/blog/satori-threat-intelligence-disruption-badbox-2-0/), [2](https://wininlifeacademy.com/blog/top-10-wireshark-filters/)]
•	Filter: dns oder dns.flags.response == 0
•	Worauf achten? Suchen Sie nach einem Gerät in der Spalte Source, das auffällig viele DNS-Anfragen im Sekundentakt abfeuert (oft nach kryptischen chinesischen Domains oder unbekannten dynamischen DNS-Adressen). Haben Sie das Gerät gefunden, merken Sie sich dessen lokale IP (z. B. 192.168.2.[1](https://live.paloaltonetworks.com/t5/general-topics/badbox-malware/td-p/1248978)15). [1, [2](https://insights.profitap.com/the-best-wireshark-filters-for-troubleshooting), [3](https://wininlifeacademy.com/blog/top-10-wireshark-filters/), [4](https://www.helpnetsecurity.com/2026/08/24/android-malware-car-head-unit-badbox/)]
2. Der IP-Verkehrsfilter (Aktivitäten der Box isolieren)
Sobald Sie die IP-Adresse des verdächtigen Geräts kennen, isolieren Sie dessen gesamten Datenverkehr und blenden das normale "Hintergrundrauschen" Ihres PCs aus: [[1](https://insights.profitap.com/14-powerful-wireshark-filters-to-use)]
•	Filter: ip.addr == 192.168.2.X and not (arp or icmp)
•	(Ersetzen Sie 192.168.2.X durch die IP der Box) [[1](https://insights.profitap.com/14-powerful-wireshark-filters-to-use), [2](https://insights.profitap.com/the-best-wireshark-filters-for-troubleshooting)]
3. Der Proxy- und Werbebetrug-Filter (Verhalten analysieren)
BadBox klinkt sich tief in die Firmware ein und lädt im Hintergrund unbemerkt Apps herunter, fälscht Werbeklicks oder vermietet Ihren Internetanschluss als kriminellen Proxy. [[1](https://www.reddit.com/r/de_EDV/comments/1pk23pg/mail_telekom_schadsoftware_badbox/), [2](https://www.securityweek.com/first-malware-built-specifically-for-car-head-units-fuels-botnet/), [3](https://www.helpnetsecurity.com/2026/08/24/android-malware-car-head-unit-badbox/)]
•	Filter: http.request or tls.handshake.type == 1
•	Worauf achten? Schauen Sie im HTTP-Verkehr nach ungewöhnlichen User-Agent-Einträgen (z. B. veraltete Android-Versionen) oder HTTP-GET-Aufrufen zu Werbenetzwerken, obwohl niemand das Gerät benutzt. [[1](https://insights.profitap.com/14-powerful-wireshark-filters-to-use), [2](https://yashpawar1199.medium.com/wireshark-filters-for-threat-detection-medium-writeup-43fd4e452ec0)]
⚠️ Wichtiger Hinweis zu BadBox-Geräten
Laut Analysen des BSI und der [Telekom](https://www.telekom.de/hilfe/internet-telefonie/sicherheit/badbox) ist die BadBox-Malware fest in der Firmware (Betriebssystem) der betroffenen Billig-Geräte verankert. [[1](https://cool-web.de/blog/h20-pro-aliexpress-tvbox-badbox-malware-analyse-dns-web-internet-kommunikation.htm), [2](https://www.reddit.com/r/de_EDV/comments/1pk23pg/mail_telekom_schadsoftware_badbox/), [3](https://www.telekom.de/hilfe/internet-telefonie/sicherheit/badbox)]
•	Sie kann nicht durch einen Virenscanner oder Werksreset gelöscht werden.
•	Die einzige sichere Lösung: Sobald Sie das Gerät via Wireshark oder über die Router-Geräteliste anhand der IP/MAC-Adresse identifiziert haben, sollten Sie es dauerhaft vom Strom trennen und entsorgen.

ip.addr == 172.29.17.61 and tls.handshake.type == 1

Speedrouter Snart 4 Telekom (man muss im Router eingeloggt sein um den logger Starten/Stoppen)
http://speedport.ip/engineer/html/capture.html


<img width="1259" height="794" alt="Speedbox-Logger-pcap" src="https://github.com/user-attachments/assets/20ece4d5-3ec5-45a5-a037-9a249e8e8069" />

HINWEIS:
Die privaten (lokalen) Bereiche laut Standard (RFC 1918):

10.0.0.0 – 10.255.255.255 (10.)
172.16.0.0 – 172.31.255.255 (172.16. – 172.31.)
192.168.0.0 – 192.168.255.255 (192.168.)

Wenn dein Speedport also ein anderes lokales Netz benutzt, das nicht unter diese drei fällt, müsste es ergänzt werden.

-------------------
Mit Wireshark
-------------------
Schadsoftware suchen:

dns.flags.response == 0 && (dns.qry.name matches "\.(top|xyz|su|pw|cc|icu)$" || dns.qry.name matches "api|c2|connect")


dns.flags.response == 0 && (dns.qry.name matches r"\.(top|xyz|su|pw|cc|icu)$" || dns.qry.name matches r"api|c2|connect")

Die "Malformed Packets" isolieren

_ws.malformed || expert.severity == error

_ws.malformed

Der DNS-Filter (Suche nach BadBox-Servern)

dns.flags.response == 0 && (dns.qry.name contains ".top" || dns.qry.name contains ".xyz" || dns.qry.name contains ".cc" || dns.qry.name contains "tvsnapp" || dns.qry.name contains "giddy" || dns.qry.name contains "echojoy")

Erwartetes Ergebnis: Wenn hier Anfragen von einer Android-TV-Box oder einem No-Name-Tablet auftauchen, ist das ein kritischer Treffer.

Der HTTP-API-Filter (Suche nach der Infektions-Aktivität)

http.request.method == "POST" && (http.request.uri contains "terminal" || http.request.uri contains "apiInfo" || http.request.uri contains "client")


Erwartetes Ergebnis: Sehen Sie hier ein No-Name-Gerät, das Daten per POST an eine Ihnen unbekannte IP-Adresse sendet? Dann sollten Sie per Rechtsklick auf das Paket ➔ Follow ➔ HTTP Stream den Inhalt prüfen.

Der Proxy-Filter (Suche nach dem Daten-Missbrauch)

tcp.port == 1080 || tcp.port == 8080 || tcp.port == 3128

Erwartetes Ergebnis: Ein Smart-TV oder eine Streaming-Box hat absolut keinen Grund, Traffic auf Port 1080 (Socks) zu verarbeiten. Taucht hier viel Datenverkehr auf, fungiert das Gerät mit hoher Wahrscheinlichkeit als Botnetz-Knoten.


Profi-Tipp für die Netzwerkanalyse (Ausschlussverfahren)

Da Sie vorhin die legitime Domain ://samsungpositioning.com gefunden haben, können Sie diese (und andere bekannte Geräte) ganz einfach ausblenden, um das "Rauschen" im Protokoll zu reduzieren:

! (dns.qry.name contains "samsung")
Sie können das auch mit dem DNS-Filter kombinieren:

dns.flags.response == 0 && (dns.qry.name contains ".top") && ! (dns.qry.name contains "samsung")

Schlägt einer dieser Filter bei Ihnen an und zeigt Pakete eines bestimmten Geräts aus Ihrem Heimnetzwerk?

<img width="1259" height="794" alt="BadBox-2" src="https://github.com/user-attachments/assets/5b598a84-4440-4efc-86a9-82c4e2539e23" />


Farbcodierung:<br>
🔴 Rot = erhöhter Traffic (über dynamischem Schwellenwert)<br>
🟠 Orange = >50 Verbindungen (BadBox-Verdacht)<br>
🔵 Blau = normal<br>




