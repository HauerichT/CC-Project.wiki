# Entwicklung und Vergleich einer FileStorage-Webapp unter verschiedenen Cloud-Deployment-Modellen

---

## Projektbeschreibung

Im Rahmen des Wahlmoduls Cloud Computing im 5. Semester des Bachelorstudiengangs Informatik an der Hochschule Bielefeld wird in dieser Projektarbeit eine praxisorientierte Anwendung der im Modul erlernten Konzepte und Technologien umgesetzt. Ziel ist es, eine FileStorage-Webanwendung zu entwickeln, die es Nutzer:innen ermöglicht, Dateien hoch- und herunterzuladen sowie zu verwalten.  

Die Anwendung wird sowohl in einer Public Cloud (Microsoft Azure) als auch in einer Private Cloud als On-Premises-Lösung (auf einem Raspberry Pi) bereitgestellt. Die beiden Bereitstellungsmodelle werden anschließend anhand von Metriken wie Leistung, Kosten und Skalierbarkeit verglichen und analysiert, um die Vor- und Nachteile der einzelnen Ansätze herauszuarbeiten.


### Hintergrund und Motivation

Cloud Computing ist ein wichtiges Thema in der IT, da es flexible und skalierbare Lösungen für verschiedene Anwendungsbereiche ermöglicht. Viele Unternehmen stehen jedoch vor der Frage, ob sie eine Public Cloud oder eine Private Cloud nutzen sollen. Beide Ansätze haben ihre Vor- und Nachteile, die je nach Anforderungen wie Kosten, Sicherheit oder Leistung unterschiedlich gewichtet werden können.  

Mit diesem Projekt möchte ich beide Ansätze besser verstehen und deren Unterschiede anhand einer praxisnahen Anwendung, einer FileStorage-Webapp, vergleichen. Ziel ist es, herauszufinden, welche Vorteile und Herausforderungen sich in realen Szenarien ergeben und wie diese Cloud-Modelle effektiv eingesetzt werden können.  

---

## Relevanz zu Cloud-Computing-Themen
???


### Warum Public Cloud vs. Private Cloud (als On-Premise)?

In diesem Projekt wurde die Entscheidung getroffen, sowohl die Public Cloud als auch die Private Cloud (On-Premise) zu betrachten, um die unterschiedlichen Einsatzmöglichkeiten und Auswirkungen auf die Entwicklung und Bereitstellung einer Webanwendung zu untersuchen. Die Wahl dieser beiden Modelle ermöglicht es, einen praktischen Vergleich anzustellen, insbesondere im Hinblick auf Leistung, Kosten und Benutzerfreundlichkeit. Angesichts der zunehmenden Bedeutung von Datenschutz und Sicherheitsanforderungen ist es wichtig, beide Ansätze zu betrachten und deren Relevanz für moderne Cloud-Anwendungen besser zu verstehen.


### Warum FileStorage-Webapp?

Die Entwicklung einer FileStorage-Webapp ist ein besonders geeigneter Anwendungsfall, um die verschiedenen Cloud-Computing-Modelle zu untersuchen, da die Verwaltung und Speicherung von Dateien in der Cloud eine häufige und grundlegende Funktion in vielen IT-Szenarien darstellt. Eine FileStorage-Webapp ermöglicht es Nutzer:innen, Dateien hochzuladen, herunterzuladen und zu verwalten – grundlegende Funktionen, die für den Betrieb zahlreicher Anwendungen wichtig sind.

Zusätzlich bietet eine solche Webapp eine ausgezeichnete Grundlage für den Vergleich der Performance unterschiedlicher Cloud-Infrastrukturen. Durch die Durchführung von Datei-Uploads, -Downloads und -Verwaltung können relevante Metriken wie Antwortzeiten, Übertragungsgeschwindigkeiten und Skalierbarkeit unter verschiedenen Cloud-Umgebungen getestet werden. So können fundierte Vergleiche zwischen der Public Cloud und einer Private Cloud (On-Premises) in Bezug auf Leistung, Kosten und Benutzerfreundlichkeit erstellt werden. Diese praxisorientierte Herangehensweise bietet somit nicht nur einen theoretischen, sondern auch einen messbaren Vergleich der beiden Bereitstellungsmodelle.

---

## Technologie-Stack
**Frontend:** 

Das Frontend wird in **React** mit MaterialUI als component library entwickelt und soll eine benutzerfreundliche Oberfläche für Dateioperationen bieten.  


**Backend:** 

Das Backend wird mit **Node.js** und dem **Express-Framework** umgesetzt, um eine RESTful API für die Kommunikation mit dem Frontend und der Datenbank bereitzustellen.  


**Datenbank:** 

**MySQL** dient als relationale Datenbank, die alle Metadaten zu hochgeladenen Dateien speichert.


**File Storage:**  

Je nach Cloud-Deployment-Modell wird der Speicherort der Dateien variiert:  
- **Public Cloud:** Azure Blob Storage.  
- **Private Cloud:** Nextcloud auf einem Raspberry Pi.


**Containerisierung:**

Die gesamte Anwendung wird mit **Docker** containerisiert um die Portabilität zwischen den Cloud-Umgebungen zu gewährleisten. Für die lokale Entwicklung und Tests kommt **Docker Compose** zum Einsatz.


**Public Cloud Deployment:**

In der **Public Cloud** wird die Webapp vollständig auf **Microsoft Azure** bereitgestellt. Dabei werden folgende Dienste genutzt:
- **Azure App Service**: Hosting für Frontend und Backend.  
- **Azure Database for MySQL**: Datenbank für Metadaten.  
- **Azure Blob Storage**: Speicherung der Dateien.    


**Private Cloud Deployment als On-Premise (Raspberry Pi mit Nextcloud):**

Die Anwendung wird auf einem **Raspberry Pi** welcher als Private Cloud fungiert betrieben. Die Infrastruktur umfasst:  
- **Docker-Container** für Frontend, Backend und Datenbank.  
- **Nextcloud** und Nextcloud-API für Dateioperationen und Speicherverwaltung.  


### Warum diese Technologien?
Die Wahl der Technologien für dieses Projekt wurde auf Grundlage ihrer Eignung für eine skalierbare, flexible und benutzerfreundliche FileStorage-Webanwendung getroffen.

**React mit MaterialUI** wurde für das Frontend gewählt, um eine interaktive und benutzerfreundliche Oberfläche zu schaffen. **Node.js** und **Express** bieten im Backend eine schnelle Entwicklung und hohe Leistungsfähigkeit, insbesondere bei der Handhabung von Dateioperationen. **MySQL** wurde für die Speicherung der Metadaten ausgewählt, da es eine zuverlässige Lösung für relationale Daten darstellt.

**Docker** sorgt für Portabilität und Flexibilität, indem die gesamte Anwendung containerisiert wird, und **Docker Compose** erleichtert die lokale Entwicklung.

**Microsoft Azure** wurde für die Public Cloud gewählt, da es eine breite Palette an optimierten Diensten für Webanwendungen bietet. Für die **Private Cloud** wurde der **Raspberry Pi mit Nextcloud** genutzt, um eine kostengünstige, kontrollierte On-Premise-Lösung bereitzustellen. Diese Technologien ermöglichen eine effiziente Implementierung und einen Vergleich der beiden Cloud-Deployment-Modelle.

---

## Projektplanung

![Diagramm Projektplanung](https://drive.google.com/file/d/16gHnhiWRtDBsUD8TwBD4gguUvrdsaF4P/view?usp=sharing)

### **Meilenstein 1: Konzeption und Planung (2. Dez 2024, 10:15 - 16. Dez 2024, 08:45)**
...

### **Meilenstein 2: Entwicklung der Webapp (16. Dez 2024, 10:15 -  30. Dez 2024, 18:00)**
...

### **Meilenstein 3: Deployment der Cloud-Deployment-Modelle (30. Dez 2024, 18:00 -  13. Jan 2025, 18:00)**
...

### **Meilenstein 4: Vergleich und Analyse (13. Jan 2025, 18:00 -  20. Jan 2025, 18:00)**
...

### **Meilenstein 5: Dokumentation und Abgabe (20. Jan 2025, 18:00 -  7. Feb 2025, 18:00)**
...

---

## **Projektzeitplan Übersicht**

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
