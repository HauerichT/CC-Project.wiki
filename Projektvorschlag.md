Im Rahmen des Wahlmoduls Cloud Computing im 5. Semester des Bachelorstudiengangs Informatik an der Hochschule Bielefeld wird in dieser Projektarbeit eine praxisorientierte Anwendung der im Modul erlernten Konzepte und Technologien realisiert. Die Projektarbeit dient als Gelegenheit, die im Laufe des Moduls erworbenen theoretischen Kenntnisse auf ein realitätsnahes Problem anzuwenden. Ziel ist es, eine spezifische Fragestellung im Kontext von Cloud Computing zu untersuchen und diese durch eine Kombination aus praktischer Umsetzung und wissenschaftlicher Analyse zu beantworten.

Durch die Kombination von praktischer Implementierung und wissenschaftlicher Analyse leistet diese Projektarbeit einen wichtigen Beitrag zur Vertiefung der im Modul vermittelten Inhalte und fördert gleichzeitig die Fähigkeit, komplexe Probleme im Bereich Cloud Computing eigenständig zu lösen.

**Name des Studierenden:** Timo Haverich<br>
**Matrikelnummer:** 1320563<br>
**Modul:** Cloud Computing, Brunsmann, WiSe 24/25

**Git-Wiki:** [Git-Wiki](https://github.com/HauerichT/CC-Project/wiki/Projektvorschlag)

<br>

---

<br>

# Fragestellung
*Wie beeinflussen Public- und Private-Cloud-Infrastrukturen die Latenz und Verfügbarkeit von Echtzeitanwendungen, und welcher Cloud-Ansatz bietet unter vergleichbaren Bedingungen die besten Ergebnisse?*

## Thematische Einführung
In der heutigen digitalen Welt gewinnen Anwendungen, die schnelle und zuverlässige Ergebnisse innerhalb kürzester Zeiträume liefern, immer mehr an Bedeutung. Sie sind mittlerweile in vielen Bereichen, wie Kommunikation, Gesundheitswesen, Finanzen und Industrie, unverzichtbar. Solche Anwendungen stellen hohe Anforderungen an die IT-Infrastrukturen, insbesondere an deren Fähigkeit, Echtzeitleistungen zu erbringen. Um diesen Anforderungen gerecht zu werden, entscheiden sich immer mehr Unternehmen dafür, ihre Systeme und Anwendungen in die Hände externer Dienstleister und deren Infrastrukturen (Cloud-Dienste) zu legen.

Da Unternehmen und Nutzer zunehmend auf schnelle, zuverlässige und jederzeit verfügbare Dienste angewiesen sind, wird die Wahl der richtigen Cloud-Infrastruktur immer relevanter. Diese Wahl kann einen maßgeblichen Einfluss auf die relevanten Fähigkeiten von Echtzeitanwendungen haben. Es wird daher immer wichtiger, zu verstehen, wie unterschiedliche Cloud-Modelle diese Faktoren beeinflussen und welcher Ansatz in der Praxis die besten Ergebnisse für Echtzeitanwendungen liefert.

## Projektbeschreibung
Das Projekt folgt einer strukturierten Vorgehensweise, die sicherstellt, dass die Auswirkungen von Cloud-Infrastrukturen auf Echtzeitanwendungen umfassend analysiert werden. Dieses Dokument stellt die Planungsphase dar, welche das Ziel des Projekts präzisiert und die grundlegende Vorgehensweise definiert. Hierbei werden die Anforderungen an die Echtzeitanwendungen festgelegt und die wichtigsten Parameter für die spätere Evaluierung bestimmt.

Im nächsten Schritt erfolgt die Entwicklung einer Applikation, die spezifische Echtzeitanforderungen stellt. Diese Anwendung dient als Grundlage für den Test der verschiedenen Cloud-Infrastrukturen. Die Applikation wird so entwickelt, dass sie die für Echtzeitanwendungen relevanten Metriken, in einer realistischen Umgebung simuliert.

Anschließend wird die Applikation auf den zwei relevantesten Cloud-Modellen bereitgestellt. Dies umfasst die Bereitstellung der Anwendung auf jeweils einer Infrastruktur, wobei die Bedingungen so gestaltet werden, dass sie miteinander vergleichbar sind. Hierbei wird besonders darauf geachtet eine faire und konsistente Evaluierung zu ermöglichen.

In der Evaluationsphase werden die Daten aus den getesteten Cloud-Modellen analysiert. Hierbei liegt der Fokus auf der Messung der für Echtzeitanwendungen relevantesten Metriken. Die Ergebnisse aus beiden Cloud-Modellen werden miteinander verglichen, um festzustellen, welche Infrastruktur unter den gegebenen Bedingungen die besten Ergebnisse liefert.

Das Projekt wird mit einem Fazit abgeschlossen, in dem die gewonnenen Erkenntnisse zusammengefasst und eine fundierte Empfehlung ausgesprochen wird, welches Cloud-Modell für die spezifischen Anforderungen von Echtzeitanwendungen am besten geeignet ist.

## Zielsetzung
Das Ziel dieses Projekts ist es, die Auswirkungen von Cloud-Infrastrukturen auf Echtzeitanwendungen zu untersuchen und zu bewerten. Dabei liegt der Fokus auf der Analyse in Bezug auf die Cloud-Umgebungen, die für solche Anwendungen genutzt werden. Ziel ist es, herauszufinden, welche Cloud-Infrastruktur unter vergleichbaren Bedingungen die besten Ergebnisse liefert und welche Faktoren dabei eine entscheidende Rolle spielen.

Die klare Problemdefinition besteht darin, dass Echtzeitanwendungen hohe Anforderungen an die Latenz und Verfügbarkeit stellen, da sie eine sofortige Reaktion auf Benutzerinteraktionen oder Datenveränderungen erfordern. Unternehmen und Entwickler stehen dementsprechend vor der Herausforderung, die passende Cloud-Infrastruktur zu wählen, die diese Anforderungen optimal unterstützt. Das Projekt zielt darauf ab, eine fundierte Antwort auf die Frage zu geben, welcher Cloud-Ansatz unter den gegebenen Bedingungen am besten geeignet ist, um Echtzeitanwendungen bereitzustellen.

<br>

---

<br>

# Stand der Technik

## Genereller Überblick
Cloud Computing hat sich in den letzten Jahren als eine Schlüsseltechnologie in der IT-Industrie etabliert. Es bietet Unternehmen eine flexible, skalierbare und kosteneffiziente Möglichkeit, IT-Ressourcen bereitzustellen, zu verwalten und zu skalieren, ohne dass aufwendige Investitionen in lokale Infrastruktur erforderlich sind. In diesem Zusammenhang gibt es eine Vielzahl von Technologien und Konzepten, die die Effizienz und Flexibilität von Cloud-basierten Systemen steigern, insbesondere im Bereich der Echtzeitanwendungen, die schnelle, zeitkritische Reaktionen benötigen.

## Cloud Computing
Cloud Computing bezeichnet die Bereitstellung von IT-Ressourcen, wie Rechenleistung, Speicherplatz und Software, über das Internet. Es ermöglicht Nutzern den Zugriff auf diese Ressourcen, ohne dass sie diese physisch besitzen oder betreiben müssen. Das Modell basiert auf einer On-Demand-Nutzung, bei der Nutzer nur für die tatsächlich genutzten Ressourcen bezahlen. Cloud Computing wird in verschiedenen Dienst- und Bereitstellungsmodellen angeboten, die unterschiedliche Anforderungen und Szenarien bedienen.

## Echtzeitanwendungen
Echtzeitanwendungen sind Softwarelösungen, die in der Lage sind, Ergebnisse oder Reaktionen innerhalb eines festgelegten Zeitrahmens bereitzustellen. Diese Anwendungen kommen insbesondere in Bereichen wie der Kommunikation, dem Gesundheitswesen, dem Finanzsektor oder der Industrie zum Einsatz, wo jede Verzögerung oder Latenz einen erheblichen Einfluss auf die Qualität der Dienstleistung haben kann. 

Latenz bezeichnet dabei die Verzögerung zwischen der Anforderung einer Aktion und dem Zeitpunkt, an dem diese Aktion ausgeführt wird. Eine hohe Latenz kann dazu führen, dass Echtzeitanwendungen langsamer reagieren, was in zeitkritischen Bereichen wie etwa der medizinischen Notfallversorgung oder im Handel erhebliche negative Auswirkungen haben kann. 

Verfügbarkeit hingegen bezieht sich auf die Fähigkeit eines Systems, jederzeit und kontinuierlich funktionsfähig zu sein. Für Echtzeitanwendungen ist eine hohe Verfügbarkeit entscheidend, da Ausfallzeiten zu Unterbrechungen in der Dienstleistung führen und in vielen Fällen schwerwiegende Konsequenzen nach sich ziehen können. Um ihre Echtzeitfähigkeit zu gewährleisten, muss die Infrastruktur, auf der diese Anwendungen laufen, sowohl hohe Anforderungen an Latenz als auch an Verfügbarkeit erfüllen. Dies bedeutet, dass die Infrastruktur in der Lage sein muss, Anfragen schnell zu verarbeiten (geringe Latenz) und jederzeit verfügbar zu sein (hohe Verfügbarkeit), um den kontinuierlichen Betrieb der Echtzeitanwendungen sicherzustellen.

## Public / Private Cloud (Bereitstellungsmodelle)
Im Kontext von Cloud Computing gibt es verschiedene Bereitstellungsmodelle, die die Art und Weise bestimmen, wie und wo die IT-Ressourcen bereitgestellt werden. Diese Modelle spielen eine entscheidende Rolle, wenn es um den Betrieb von Echtzeitanwendungen geht, da sie die Latenz und Verfügbarkeit beeinflussen.

Bei einer Public Cloud handelt es sich um eine Infrastruktur, die von einem externen Anbieter über das öffentliche Internet bereitgestellt und gewartet wird. Die Ressourcen, wie Server, Speicher und Netzwerkkapazitäten, werden dabei mehreren Unternehmen gemeinsam zur Verfügung gestellt. Diese Cloud-Umgebung ermöglicht den Zugriff auf Infrastrukturressourcen über das Internet, wobei die Daten in Rechenzentren gespeichert werden, die geografisch verteilt sein können. Da die Ressourcen von mehreren Nutzern geteilt werden, werden sie nach Bedarf skaliert. Für Echtzeitanwendungen bedeutet dies, dass die Latenz und die Verfügbarkeit durch die geographische Verteilung der Rechenzentren und die Nutzung öffentlicher Netzwerke beeinflusst werden.

Im Gegensatz dazu wird bei einer Private Cloud eine dedizierte Infrastruktur genutzt, die entweder vor Ort beim Unternehmen (On-Premises) oder bei einem externen Anbieter betrieben wird, aber exklusiv für dieses Unternehmen bereitgestellt wird. Diese Infrastruktur ist nur für ein einziges Unternehmen zugänglich, was bedeutet, dass die Ressourcen nicht mit anderen Organisationen geteilt werden. Bei der Bereitstellung von Echtzeitanwendungen kann dies Einfluss auf die Latenz und Verfügbarkeit haben, da die Infrastruktur exklusiv für das Unternehmen reserviert ist und in der Regel zentraler positioniert werden kann, was die direkte Kontrolle über die Ressourcen ermöglicht. 

## Bezug zu Cloud Computing Themen des Moduls
In diesem Projekt werden verschiedene Aspekte des Cloud Computing berücksichtigt, die im Modul behandelt wurden und eine zentrale Rolle bei der Optimierung von Echtzeitanwendungen spielen.

Ein wichtiger Bestandteil des Projekts ist das Verständnis der Bereitstellungsmodelle (Deployment Models) im Cloud Computing. Diese Modelle bestimmen, wie die Infrastruktur bereitgestellt und verwaltet wird und beeinflussen so die Verfügbarkeit und Latenz der Echtzeitanwendungen. Das Verständnis dieser Modelle ist entscheidend, um die am besten geeignete Lösung für spezifische Echtzeitanforderungen auszuwählen.

Ein weiterer relevanter Aspekt sind die Cloud Service Provider, also die Bereitsteller der Cloud-Modelle. Cloud-Anbieter wie zum Beispiel Microsoft Azure bieten unterschiedliche Cloud-Dienste und Ressourcen, die für Echtzeitanwendungen von Bedeutung sind. Diese Plattformen bieten skalierbare Infrastruktur, spezielle Dienste für Datenverarbeitung und Analyse sowie leistungsstarke Netzwerkinfrastrukturen, die die Anforderungen moderner Echtzeitanwendungen unterstützen.

Cloud-Datenbanksysteme sind ein weiteres Thema, das für die Entwicklung und den Betrieb von Echtzeitanwendungen entscheidend ist. Cloud-Datenbanken bieten hohe Verfügbarkeit, schnelle Datenverarbeitung und ermöglichen eine skalierbare Speicherung von Daten, was für den reibungslosen Betrieb von Echtzeitanwendungen notwendig ist. Die Auswahl des richtigen Datenbankmodells, das auf der jeweiligen Cloud-Plattform läuft, beeinflusst sowohl die Performance als auch die Latenz von Anwendungen. Der Cloud-Anbieter Microsoft Azure bietet zum Beispiel Azure Database for MySQL zur Bereitstellung von Cloud-basierten Datenbanken an.

Die Containerisierung von Anwendungen, insbesondere mit Docker, ist ein weiteres zentrales Thema dieses Projekts. Docker ermöglicht es, Echtzeitanwendungen in isolierten und portablen Containern zu betreiben, was eine hohe Skalierbarkeit und Flexibilität in der Bereitstellung und Verwaltung der Anwendungen bietet. Containerisierte Anwendungen lassen sich schnell auf unterschiedlichen Cloud-Plattformen ausrollen und skalieren, was die Effizienz der Bereitstellung und den Betrieb von Echtzeitanwendungen optimiert.

Diese Themen sind wesentliche Bestandteile des Projekts, da sie die Grundlage für den erfolgreichen Betrieb und die Optimierung von Echtzeitanwendungen in der Cloud bilden. Durch die Berücksichtigung der verschiedenen Technologien und Modelle aus dem Modul Cloud Computing wird es möglich, die Anforderungen an Latenz, Verfügbarkeit und Skalierbarkeit zu erfüllen, die für Echtzeitanwendungen erforderlich sind.

<br>

---

<br>

# Lösungskonzept
Die Vorgehensweise in diesem Projekt folgt einem strukturierten, schrittweisen Ansatz, um die Auswirkungen der Public Cloud (Microsoft Azure Cloud) und der Private Cloud (auf einem Raspberry Pi) auf die Latenz und Verfügbarkeit der Echtzeitsynchronisation einer FileStorage-Webanwendung zu untersuchen. Im Folgenden wird der Ablauf des Projekts von der Planung bis zur Evaluation detailliert beschrieben, einschließlich der Meilensteine, die den Fortschritt kennzeichnen.

## Meilenstein 1: Konzeption und Planung (02.12.2024 - 16.12.2024)
Zu Beginn des Projekts erfolgt eine eingehende Untersuchung der relevanten Themen und Konzepte, um die Ausgangsbasis für das Projekt zu definieren. Diese Phase bildet die Grundlage für die gesamte Projektentwicklung. Im Fokus steht die Auswahl der Technologien sowie die Festlegung des Funktionsumfangs der FileStorage-Webanwendung, die sowohl auf der Public Cloud (Microsoft Azure) als auch auf einer Private Cloud (Raspberry Pi) bereitgestellt wird.

### 1. Auswahl der Technologien
Zunächst werden die für das Frontend (React), das Backend (Node.js und Express), die Datenbank (MySQL), die Echtzeitkommunikation (WebSockets mit Socket.IO) sowie die Latenzmessung (Prometheus und Grafana) relevanten Technologien bestimmt. Zusätzlich wird Docker als Containerisierungs-Technologie eingeführt, um die Anwendung in einer einheitlichen und skalierbaren Umgebung zu entwickeln und bereitzustellen. Dies gewährleistet eine reibungslose Portabilität zwischen den verschiedenen Cloud-Umgebungen und vereinfacht die Handhabung der Infrastruktur.

### 2. Festlegung des Funktionsumfangs der Webanwendung
Die Webanwendung soll eine vollständige FileStorage-Lösung bieten, die es Nutzern ermöglicht, Dateien hochzuladen, zu löschen und herunterzuladen. Die wichtigste Funktion ist jedoch die Echtzeitsynchronisation, bei der Änderungen an Dateien sofort auf allen verbundenen Clients angezeigt werden. Dies wird durch die Integration von WebSockets realisiert.

### 3. Entwurf der Softwarearchitektur
Eine erste Entwurfsphase umfasst die Festlegung der Architektur der Webanwendung und der Cloud-Deployment-Modelle. Die Architektur wird auf der Basis der gewählten Technologien entworfen, wobei auch die spezifischen Anforderungen der Public Cloud (Azure) und der Private Cloud (Raspberry Pi) berücksichtigt werden. Ziel ist es, eine skalierbare und robuste Anwendung zu erstellen, die in beiden Umgebungen problemlos funktioniert.

### 4. Bestimmung der Cloud-Deployment-Modelle
Es wird entschieden, dass die Webanwendung auf Microsoft Azure über Azure App Services gehostet wird und Azure Blob Storage für die Dateiablage nutzt. Azure Database for MySQL wird für die Datenbank verwendet. Auf dem Raspberry Pi wird die Webanwendung ebenfalls über Docker-Container betrieben, wobei SSD-Speicher für die Dateiablage verwendet wird. Beide Umgebungen müssen konfiguriert werden, um die Latenz und Verfügbarkeit messen zu können.

![Diagramm Softwarearchitektur](./Softwarearchitektur.jpg)

## Meilenstein 2: Entwicklung der Webanwendung (16.12.2024 - 30.12.2024 )
In dieser Phase wird die eigentliche Entwicklung der Webanwendung durchgeführt. Die wichtigsten Schritte in der Entwicklung umfassen:

### 1. Einrichtung der Entwicklungsumgebung
Eine Docker-Umgebung wird für das Frontend, Backend und die MySQL-Datenbank aufgesetzt, sodass alle Komponenten der Anwendung in isolierten, wiederholbaren Containern laufen. Dies bietet Vorteile hinsichtlich der Portabilität und Skalierbarkeit der Anwendung in verschiedenen Umgebungen, sowohl in der Public Cloud (Azure) als auch in der Private Cloud (Raspberry Pi).

### 2. Entwicklung des Frontends
Das Frontend der Webanwendung wird mit React und Material-UI entwickelt, um eine benutzerfreundliche und reaktive Oberfläche zu bieten. Nutzer können hier Dateien hochladen, löschen und herunterladen.

### 3. Entwicklung des Backends
Das Backend wird mit Node.js und Express entwickelt, um die Kommunikation zwischen Frontend und Datenbank zu ermöglichen. Die WebSocket-Kommunikation wird durch Socket.IO umgesetzt, um die Echtzeitsynchronisation zwischen den Clients sicherzustellen. Dies ermöglicht es, dass Änderungen an einer Datei in Echtzeit an alle verbundenen Clients übertragen werden, ohne dass diese manuell aktualisiert werden müssen.

### 4. Datenbankintegration
MySQL wird verwendet, um Metadaten zu den Dateien (z. B. Dateiname, -größe, Speicherort) zu speichern. Diese Metadaten werden vom Backend verwaltet und von den Frontend-Clients genutzt, um Dateien zu identifizieren und anzuzeigen.

### 5. Echtzeitkommunikation und Latenzmessung
Die WebSocket-basierte Echtzeitsynchronisation wird mit Socket.IO implementiert. Zugleich wird eine grundlegende Latenzmessung eingerichtet, die in Prometheus überwacht und mit Grafana visualisiert wird. Dies ist wichtig, um die Zeit zwischen der Nutzeraktion (z. B. dem Hochladen einer Datei) und der Synchronisation der Datei auf allen Clients zu messen.

## Meilenstein 3: Deployment der Cloud-Umgebungen (30.12.2024 - 13.01.2025)
Nach Abschluss der Entwicklung erfolgt das Deployment der Webanwendung in beiden Cloud-Umgebungen:

### 1. Deployment auf Microsoft Azure (Public Cloud)
Die Webanwendung wird auf Azure App Services gehostet, wobei Azure Blob Storage für die Speicherung der hochgeladenen Dateien und Azure Database for MySQL für die Datenbank genutzt wird. Die gesamte Infrastruktur wird auf Azure bereitgestellt und konfiguriert.

### 2. Deployment auf Raspberry Pi (Private Cloud)
Auf dem Raspberry Pi wird die Anwendung ebenfalls in Docker-Containern betrieben. Der Raspberry Pi wird mit einer SSD als Speicher für die Dateien und einer MySQL-Datenbank für die Speicherung der Metadaten ausgestattet. Prometheus wird auf dem Raspberry Pi konfiguriert, um die Latenz und Verfügbarkeit zu messen und Grafana zur Visualisierung der Ergebnisse zu verwenden.

## Meilenstein 4: Evaluation der Latenz und Verfügbarkeit (13.01.2025 - 20.01.2025)
Im vierten Meilenstein werden umfassende Tests durchgeführt, um die Latenz und Verfügbarkeit der Webanwendung in beiden Cloud-Umgebungen (Public Cloud auf Microsoft Azure und Private Cloud auf dem Raspberry Pi) zu evaluieren. 

### 1. Latenzmessung
Zu Beginn werden die Latenzwerte erfasst, die die Zeit zwischen der Benutzeraktion (z. B. dem Hochladen einer Datei) und der Synchronisation der Änderung auf allen verbundenen Clients messen. Dazu werden Zeitstempel in der WebSocket-Kommunikation implementiert und an Prometheus übermittelt. Prometheus sammelt die Zeitstempel und ermöglicht die Messung der Latenz in Echtzeit. Grafana wird verwendet, um diese Latenzdaten zu visualisieren, sodass schnell erkennbar ist, wie lange es dauert, bis eine Änderung auf allen Clients sichtbar wird. Diese Daten sind besonders wichtig, um die Leistungsunterschiede zwischen der Public Cloud (Azure) und der Private Cloud (Raspberry Pi) zu analysieren.

### 2. Verfügbarkeitsmessung
Für die Messung der Verfügbarkeit werden Health-Check-Endpunkte für die Webanwendung implementiert. Diese Endpunkte überwachen die Verfügbarkeit des Frontends, des Backends und der MySQL-Datenbank. Prometheus fragt diese Endpunkte regelmäßig ab und erfasst die Ergebnisse. Falls ein Endpunkt nicht erreichbar ist oder Fehler meldet, wird dies sofort in den Metriken protokolliert. Um die Verfügbarkeit unter Last zu testen, werden simulierte Nutzeranfragen mit Artillery erzeugt. Das Tool Artillery simuliert eine hohe Anzahl gleichzeitiger Anfragen, um die Stabilität und Reaktionsfähigkeit der Webanwendung unter realistischen Lastbedingungen zu prüfen. Die gesammelten Verfügbarkeitsmetriken werden in Prometheus gespeichert und in Grafana visualisiert, um die Stabilität und Performance der Anwendung zu bewerten.

### 3. Vergleich der Cloud-Umgebungen
Während dieser Phase wird auch ein Vergleich der beiden Cloud-Umgebungen durchgeführt. Es wird ermittelt, wie sich die Latenz und Verfügbarkeit in der Public Cloud (Azure) im Vergleich zur Private Cloud (Raspberry Pi) unterscheiden und welche Infrastruktur unter realistischen Bedingungen besser abschneidet. Alle relevanten Daten, wie Latenzzeiten und Verfügbarkeitsmetriken, werden erfasst und analysiert, um die Leistungsfähigkeit der Webanwendung zu bewerten und Verbesserungspotenziale zu identifizieren.

### Meilenstein 5: Fazit und Dokumentation (20.01.2025 - 07.12.2025)
Im abschließenden Schritt werden die Ergebnisse des Projekts zusammengefasst und die Auswirkungen der verschiedenen Cloud-Infrastrukturen auf die Latenz und Verfügbarkeit der Webanwendung analysiert. Der Projektbericht wird erstellt, in dem alle durchgeführten Tests, die verwendeten Methoden und die Ergebnisse detailliert beschrieben werden. In der Dokumentation wird auch die Wahl der Infrastruktur für unterschiedliche Anwendungsfälle bewertet und Empfehlungen ausgesprochen.

Alle Projektmaterialien, einschließlich der Codebasis und der Testergebnisse, werden bis zum festgelegten Abgabetermin eingereicht.

<br>

---

<br>

# Meilensteinplan

**Meilenstein 1: Konzeption und Planung (02.12.2024 - 16.12.2024)**  
- Auswahl relevanter Themen (Public Cloud, Private Cloud, Latenz, Verfügbarkeit).  
- Festlegung des Funktionsumfangs der FileStorage-Webanwendung.  
- Entwurf der Softwarearchitektur und Cloud-Deployment-Modelle (Azure und Raspberry Pi).

**Meilenstein 2: Entwicklung der Webapplikation (16.12.2024 - 30.12.2024)**  
- Einrichtung der Entwicklungsumgebung für Frontend, Backend und Datenbank.  
- Implementierung der CRUD-Operationen und Echtzeitsynchronisation der Webanwendung.  
- Integration von Docker zur Standardisierung der Entwicklungsumgebung.

**Meilenstein 3: Deployment der Cloud-Modelle (30.12.2024 - 13.01.2025)**  
- Beschaffung und Konfiguration der Infrastruktur (Azure und Raspberry Pi).  
- Deployment der Webanwendung in der Public Cloud (Azure) und der Private Cloud (Raspberry Pi).  
- Integration von Cloud-Diensten.

**Meilenstein 4: Evaluation (13.01.2025 - 20.01.2025)**  
- Durchführung von Tests zur Messung der Latenz und Verfügbarkeit in beiden Cloud-Umgebungen.  
- Analyse der Ergebnisse und Ableitung von Empfehlungen für die Wahl der richtigen Cloud-Infrastruktur.

**Meilenstein 5: Abschluss und Dokumentation (20.01.2025 - 07.02.2025)**  
- Erstellung des Projektberichts mit umfassender Analyse der Testergebnisse und Bewertung der Cloud-Infrastrukturen.  
- Abgabe aller Projektmaterialien bis zum 7. Februar 2025.