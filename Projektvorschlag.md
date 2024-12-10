# Entwicklung und Vergleich einer FileStorage-Webapp unter verschiedenen Cloud-Deployment-Modellen

---

## Projektbeschreibung
Im Rahmen des Wahlmoduls Cloud Computing des 5. Semesters im Studiengang Bachelor Informatik an der Hochschule Bielefeld wird in dieser Projektarbeit eine praxisnahe Anwendung der im Modul vermittelten Konzepte und Technologien umgesetzt. Ziel dieses Projekts ist die Entwicklung einer File Storage Webapp, die Benutzer in die Lage versetzt, Dateien hochzuladen, herunterzuladen, zu verwalten und sicher zu speichern.

Besonderer Fokus liegt dabei auf der Implementierung und dem Vergleich von drei verschiedenen Cloud-Deployment-Modellen:
1. Public Cloud: Nutzung einer kommerziellen Plattform (Microsoft Azure).
2. Private Cloud: Deployment auf einer dedizierten Hardware-Infrastruktur (Raspberry Pi).
3. Hybrid Cloud: Kombination der Public- und Private-Cloud-Ansätze für eine verteilte Infrastruktur.


### Hintergrund und Motivation

Cloud Computing ist ein fundamentaler Bestandteil moderner IT-Infrastrukturen und bietet Unternehmen und Entwicklern gleichermaßen zahlreiche Vorteile. Es ermöglicht die dynamische Bereitstellung von Ressourcen, hohe Skalierbarkeit und Flexibilität bei gleichzeitig optimierter Ressourcennutzung. Die Vielfalt an **Bereitstellungsmodellen** – Public, Private und Hybrid Cloud – erlaubt es, die spezifischen Anforderungen von Unternehmen oder Anwendungen zielgerichtet zu adressieren.  

In diesem Projekt wird die praktische Anwendung dieser Konzepte durch die Entwicklung und den Vergleich einer **FileStorage-Webapp** umgesetzt. Diese Webapp wird so konzipiert, dass sie unter den drei wichtigsten Cloud-Deployment-Modellen bereitgestellt werden kann. Dadurch wird der Einfluss der Cloud-Architektur auf Aspekte wie Kosten, Leistung, Performanz, Sicherheit und Skalierbarkeit untersucht.  


### Projektziel

Das Hauptziel dieses Projekts besteht darin, eine moderne **FileStorage-Webapp** zu entwickeln, die es Benutzern erlaubt, Dateien sicher hochzuladen, herunterzuladen und zu verwalten. Neben der Implementierung der Anwendung liegt der Fokus primär auf der Bereitstellung der Webapp in drei verschiedenen Cloud-Umgebungen – Public, Private und Hybrid Cloud. Dabei werden innovative Cloud-Technologien wie **Docker**, **Azure**, **Nextcloud** eingesetzt, um eine praxisnahe und technologische Vertiefung zu gewährleisten.  

Die Ergebnisse sollen zeigen, wie die Wahl des Cloud-Deployment-Modells die Leistungsfähigkeit und Effizienz einer Anwendung beeinflusst.  

---

## **Relevanz zu Cloud-Computing-Themen**

Das Projekt verbindet mehrere zentrale Themen aus dem Bereich Cloud Computing und ermöglicht eine tiefgehende Auseinandersetzung mit den folgenden Aspekten:  

**Bereitstellungsmodelle (Cloud-Deployment-Modelle):**  
Die Unterscheidung und praktische Umsetzung der drei wesentlichen Cloud-Deployment-Modelle (Public, Private und Hybrid Cloud) steht im Mittelpunkt des Projekts. Insbesondere wird die Hybrid Cloud als Kombination der Vorteile beider Welten evaluiert.  

**Containerisierung und Orchestrierung:**  
Die Anwendung wird vollständig containerisiert, um die Portabilität und Skalierbarkeit zu maximieren. Dabei wird **Docker** eingesetzt, unterstützt durch **Docker Compose** für die lokale Entwicklung und Tests.  

**Cloud Service Providers:**  
Für das Public-Cloud-Deployment wird **Microsoft Azure** verwendet. Dies erlaubt eine detaillierte Betrachtung moderner Cloud-Dienste wie **Azure App Service**, **Azure Blob Storage** und **Azure Database for MySQL**.  

**Cloud Security:**  
Die Sicherheit der Anwendung wird sowohl in der Public als auch in der Private Cloud betrachtet. Verschlüsselung, Zugriffskontrolle und Datenintegrität sind zentrale Evaluationskriterien.  

---

## Umsetzung FileStorage-Webapp

### Warum FileStorage-Webapp?
Eine **FileStorage-Webapp** ist besonders geeignet, um die verschiedenen Aspekte des **Cloud Computing** praktisch zu untersuchen. Sie ermöglicht das Speichern, Verwalten und Teilen von Dateien, was in der digitalen Welt sowohl für Unternehmen als auch für Privatpersonen von großer Bedeutung ist. Durch die Nutzung von **Public Cloud (Azure)**, **Private Cloud (Raspberry Pi mit Nextcloud)** und **Hybrid Cloud** können wichtige Themen wie **Skalierbarkeit**, **Sicherheit**, **Kosten** und **Verfügbarkeit** direkt verglichen und analysiert werden. Die Webapp bietet außerdem die Möglichkeit, Echtzeit-Datenmanagement und Synchronisation zu implementieren. Sie ist einfach zu entwickeln und bietet einen praktischen Einstieg in die Arbeit mit modernen Cloud-Technologien, während sie gleichzeitig eine breite Anwendbarkeit in der realen Welt hat.

Die Webapp wird mit einem modernen Technologie-Stack umgesetzt, um sowohl die Anforderungen der Anwendung als auch der Cloud-Deployment-Modelle zu erfüllen.  

### Funktionalitäten
- Authentifizierung: Nutzer können sich registrieren und anmelden, um ihre Dateien sicher zu verwalten.
- Datei-Upload: Nutzer können Dateien von Dateien vom Computer hochladen.
- Dateiliste: Alle hochgeladenen Dateien werden in einer übersichtlichen Liste angezeigt, inklusive Name, Größe und Datum des Uploads.
- Datei-Download: Nutzer können einzelne oder mehrere Dateien herunterladen.
- Benachrichtigungen: Erfolgreiche Uploads und Downloads werden visuell angezeigt.
- Cloud-Sharing: Nutzer können Dateien teilen (z.B. mittels Link).
- CRUD-Operationen: Es ermöglicht das Erstellen, Abrufen, Aktualisieren und Löschen von Dateien in der Datenbank.
- Dateiverwaltung: Es verwaltet die Interaktion mit dem jeweiligen Speichersystem (Azure Blob Storage für die Public Cloud, Nextcloud für die Private Cloud und deren Kombination für die Hybrid Cloud).

### Technologie-Stack

- **Frontend:**  
  Das Frontend wird in **React** mit MaterialUI als component library entwickelt und soll eine benutzerfreundliche Oberfläche für Dateioperationen bieten.  
- **Backend:**  
  Das Backend wird mit **Node.js** und dem **Express-Framework** umgesetzt, um eine RESTful API für die Kommunikation mit dem Frontend und der Datenbank bereitzustellen.  
- **Datenbank:**  
  **MySQL** dient als relationale Datenbank, die alle Metadaten zu hochgeladenen Dateien speichert. Die Datenbank wird in Docker-Containern betrieben, was Flexibilität und Portabilität gewährleistet.  
- **File Storage:**  
  Je nach Cloud-Deployment-Modell wird der Speicherort der Dateien variiert:  
  - **Public Cloud:** Azure Blob Storage.  
  - **Private Cloud:** Nextcloud auf einem Raspberry Pi.  
  - **Hybrid Cloud:** Kombination aus Azure und Nextcloud.  

### **Containerisierung**

Die gesamte Anwendung wird mit **Docker** containerisiert. Für die lokale Entwicklung und Tests kommt **Docker Compose** zum Einsatz. Dies bietet folgende Vorteile:  
- Konsistente Entwicklungsumgebung.  
- Portabilität zwischen Cloud-Umgebungen.  
- Reduzierter Konfigurationsaufwand bei Deployments.  

---

## **Cloud-Deployment-Technologien**

### **Public Cloud Deployment (Microsoft Azure)**

In der Public Cloud wird die Webapp vollständig auf **Microsoft Azure** bereitgestellt. Dabei werden folgende Dienste genutzt:  
- **Azure App Service**: Hosting für Frontend und Backend.  
- **Azure Database for MySQL**: Datenbank für Metadaten.  
- **Azure Blob Storage**: Speicherung der Dateien.  

### **Private Cloud Deployment (Raspberry Pi mit Nextcloud)**

Die Anwendung wird auf einem **Raspberry Pi** welcher als Private Cloud fungiert betrieben. Die Infrastruktur umfasst:  
- **Docker-Container** für Frontend, Backend und Datenbank.  
- **Nextcloud** für Dateioperationen und Speicherverwaltung.  

### **Hybrid Cloud Deployment**

Die Hybrid-Cloud-Infrastruktur kombiniert die Stärken beider Welten:  
- **Frontend:** Gehostet auf Azure App Service (Public Cloud).  
- **Backend:** Betrieb auf dem Raspberry Pi (Private Cloud).  
- **Datenbank:** Azure Database for MySQL (Public Cloud).  
- **File Storage:** Nextcloud auf dem Raspberry Pi (Private Cloud).  

---

## **Begründung der Wahl der Technologien**

Die Entscheidung für die Auswahl spezifischer Technologien wie **Microsoft Azure**, **Raspberry Pi**, **Docker** und **Nextcloud** basiert auf mehreren Faktoren, die sowohl den Anforderungen des Projekts als auch den technologischen Aspekten von Cloud Computing entsprechen. Jede Technologie wurde mit dem Ziel gewählt, nicht nur aktuelle Cloud-Architekturen und ihre Anwendungsmöglichkeiten zu veranschaulichen, sondern auch eine praxisnahe und realistische Lösung für das Problem des File Storages zu bieten.

### **1. Microsoft Azure (Public Cloud)**

Microsoft Azure wurde als Plattform für die **Public Cloud** gewählt, weil es eine der führenden Cloud-Plattformen weltweit ist und eine breite Palette an modernen, skalierbaren und sicheren Diensten bietet. Azure stellt speziell für die Anforderungen des Projekts leistungsstarke Tools zur Verfügung, wie **Azure Blob Storage** für die Dateiablage, **Azure App Service** für das Hosting der Webapp und **Azure Database for MySQL** für die relationale Datenbank. Azure bietet auch hohe Verfügbarkeit, Sicherheit, Skalierbarkeit und Monitoring-Tools, die für die Analyse der Anwendung und die Durchführung von Lasttests von entscheidender Bedeutung sind.

Die Wahl von **Azure** ist also sinnvoll, da sie nicht nur ein robustes und sicheres Cloud-Umfeld bietet, sondern auch ideal für die Analyse und den Vergleich der Public Cloud in Verbindung mit den anderen Cloud-Deployment-Modellen ist.

### **2. Raspberry Pi (Private Cloud)**

Die Entscheidung, den **Raspberry Pi** für das Private-Cloud-Modell zu verwenden, ist aus mehreren Gründen pragmatisch und lehrreich. Ein Raspberry Pi ist eine kostengünstige Lösung, um eine Private Cloud-Infrastruktur zu realisieren. Im Vergleich zu traditionellen Servern oder Virtual Machines ist die Hardware kostengünstig und leicht zugänglich. Außerdem wollte ich mir schon länger einen Raspberry Pi zulegen. Raspberry Pi ermöglicht es, die Anwendung lokal zu betreiben, wodurch ein tiefgehendes Verständnis für die Konfiguration und das Management einer Private Cloud gewonnen wird. Durch die Integration von **Nextcloud** auf dem Raspberry Pi lässt sich eine funktionale, private Speicherlösung umsetzen, die ähnlich wie kommerzielle Cloud-Dienste funktioniert, jedoch die Kontrolle und Flexibilität über die Daten lokal behält.

Durch den Einsatz eines **Raspberry Pi** als Private Cloud-Infrastruktur können die Vorteile einer **dedizierten Infrastruktur** auf kleiner Skala getestet werden. Dies ermöglicht einen direkten Vergleich mit der Public Cloud hinsichtlich Performance, Kosten und Sicherheitsfragen.

### **3. Docker und Docker Compose (Containerisierung)**

Die Wahl von **Docker** und **Docker Compose** zur Containerisierung der Webanwendung basiert auf den Vorteilen, die die Containerisierung bietet. Container bieten eine konsistente Umgebung für die Anwendung, unabhängig davon, ob diese in der Public Cloud, auf dem Raspberry Pi oder lokal betrieben wird. Container ermöglichen zudem eine einfache Skalierung der Anwendung und die schnelle Bereitstellung zusätzlicher Instanzen, falls erforderlich. Docker abstrahiert die zugrunde liegende Infrastruktur, was zu einer höheren Unabhängigkeit von spezifischen Cloud-Providern führt. Dies erleichtert die Implementierung und den Betrieb über verschiedene Cloud-Umgebungen hinweg.

**Docker Compose** ermöglicht es, mehrere Docker-Container für verschiedene Komponenten (Frontend, Backend, Datenbank, Nextcloud) gleichzeitig zu verwalten und lokal zu testen, was die Entwicklungs- und Testphasen deutlich beschleunigt.

---

## **Vergleich und Analyse**

Die drei Cloud-Deployment-Modelle werden anhand der folgenden Metriken analysiert:  
1. **Kosten:** Vergleich der laufenden Kosten zwischen Azure und der Raspberry-Pi-Infrastruktur.  
2. **Performance:** Messung von Antwortzeiten, Ladezeiten und Dateiübertragungsgeschwindigkeiten.  
3. **Sicherheit:** Bewertung von Zugriffskontrollen, Datenverschlüsselung und Integrität.  
4. **Skalierbarkeit:** Belastungstests zur Analyse der maximalen Kapazität und Verfügbarkeit.  

---

## **Projektzeitplan**

### **Meilenstein 1: Konzeption und Planung (2. Dez 2024, 10:15 - 16. Dez 2024, 08:45)**
- Ideenfindung basierend auf behandelten Themen.
- Definition des Funktionsumfangs der Webapp.  
- Festlegung der Webapp Softwarearchitektur.
- Definition und Struktur der Cloud-Deployment-Modelle.
- Beschaffung und Konfiguration der Infrastruktur (Azure-Konto, Raspberry Pi).  

### **Meilenstein 2: Entwicklung der Webapp (16. Dez 2024, 10:15 -  30. Dez 2024, 18:00)**

- Initialisierung von Frontend, Backend und Datenbank in lokalen Umgebung.
- Implementierung der Webapp mit allen CRUD-Operationen.
- Testen der Anwendung in einer lokalen Umgebung mit Docker Compose.  

### **Meilenstein 3: Deployment der Cloud-Deployment-Modelle (30. Dez 2024, 18:00 -  13. Jan 2025, 18:00)**

- Konfiguration der Cloud-Anwendungen (Azure als Public-Cloud, Raspberry Pi als Private-Cloud).
- Deployment in Public, Private und Hybrid Cloud.
- Integration der spezifischen Cloud-Dienste.

### **Meilenstein 4: Vergleich und Analyse (13. Jan 2025, 18:00 -  20. Jan 2025, 18:00)**
- Durchführung von Tests und Erhebung der Metriken.  
- Analyse der Ergebnisse und Ableitung von Empfehlungen.  

### **Meilenstein 5: Dokumentation und Abgabe (20. Jan 2025, 18:00 -  7. Feb 2025, 18:00)**
- Erstellung des Projektberichts mit umfassender Analyse.  
- Aufbereitung eines Screencast-Videos zur Demonstration aller Cloud-Deployments.  
- Abgabe aller Artefakte bis **7. Februar 2025, 18:00 Uhr**.  
