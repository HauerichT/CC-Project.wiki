# **Projektvorschlag: Entwicklung und Vergleich einer FileStorage-Webapp unter verschiedenen Cloud-Deployment-Modellen**

---

## **Projektbeschreibung**

### **Hintergrund und Motivation**

Cloud Computing ist ein fundamentaler Bestandteil moderner IT-Infrastrukturen und bietet Unternehmen und Entwicklern gleichermaßen zahlreiche Vorteile. Es ermöglicht die dynamische Bereitstellung von Ressourcen, hohe Skalierbarkeit und Flexibilität bei gleichzeitig optimierter Ressourcennutzung. Die Vielfalt an **Bereitstellungsmodellen** – Public, Private und Hybrid Cloud – erlaubt es, die spezifischen Anforderungen von Unternehmen oder Anwendungen zielgerichtet zu adressieren.  

In diesem Projekt wird die praktische Anwendung dieser Konzepte durch die Entwicklung und den Vergleich einer **FileStorage-Webapp** umgesetzt. Diese Webapp wird so konzipiert, dass sie unter den drei wichtigsten Cloud-Deployment-Modellen bereitgestellt werden kann. Dadurch wird der Einfluss der Cloud-Architektur auf Aspekte wie Kosten, Leistung, Sicherheit und Skalierbarkeit untersucht.  

### **Projektziel**

Das Hauptziel dieses Projekts besteht darin, eine moderne **FileStorage-Webapp** zu entwickeln, die es Benutzern erlaubt, Dateien sicher hochzuladen, herunterzuladen und zu verwalten. Neben der Implementierung der Anwendung liegt der Fokus auf der Bereitstellung der Webapp in drei verschiedenen Cloud-Umgebungen – Public, Private und Hybrid Cloud. Dabei werden innovative Cloud-Technologien wie **Docker**, **Azure**, **Nextcloud** und **Infrastructure as Code (IaC)** eingesetzt, um eine praxisnahe und technologische Vertiefung zu gewährleisten.  

Die Ergebnisse sollen zeigen, wie die Wahl des Deployment-Modells die Leistungsfähigkeit und Effizienz einer Anwendung beeinflusst.  

---

## **Relevanz zu Cloud-Computing-Themen**

Das Projekt verbindet mehrere zentrale Themen aus dem Bereich Cloud Computing und ermöglicht eine tiefgehende Auseinandersetzung mit den folgenden Aspekten:  

1. **Bereitstellungsmodelle (Deployment Models):**  
   Die Unterscheidung und praktische Umsetzung der drei wesentlichen Modelle (Public, Private und Hybrid Cloud) steht im Mittelpunkt des Projekts. Insbesondere wird die Hybrid Cloud als Kombination der Vorteile beider Welten evaluiert.  

2. **Containerisierung und Orchestrierung:**  
   Die Anwendung wird vollständig containerisiert, um die Portabilität und Skalierbarkeit zu maximieren. Dabei wird **Docker** eingesetzt, unterstützt durch **Docker Compose** für die lokale Entwicklung und Tests.  

3. **Cloud Service Providers:**  
   Für das Public-Cloud-Deployment wird **Microsoft Azure** verwendet. Dies erlaubt eine detaillierte Betrachtung moderner Cloud-Dienste wie **Azure App Service**, **Azure Blob Storage** und **Azure Database for MySQL**.  

4. **Cloud Native Prinzipien:**  
   Die Webapp folgt den Prinzipien der Cloud-Native-Entwicklung, darunter **API-first-Design**, **Automatisierung** und die Nutzung von **stateless applications**.  

5. **Cloud Security:**  
   Die Sicherheit der Anwendung wird sowohl in der Public als auch in der Private Cloud betrachtet. Verschlüsselung, Zugriffskontrolle und Datenintegrität sind zentrale Evaluationskriterien.  

6. **Infrastructure as Code (IaC):**  
   Die Bereitstellung in der Public Cloud wird durch **Terraform** automatisiert, was das Prinzip der **Immutable Infrastructure** und eine konsistente Bereitstellung fördert.  

---

## **Technologische Umsetzung**

Die Webapp wird mit einem modernen Technologie-Stack umgesetzt, um sowohl die Anforderungen der Anwendung als auch der Cloud-Modelle zu erfüllen.  

### **Technologie-Stack**

- **Frontend:**  
  Das Frontend wird in **React** entwickelt und bietet eine benutzerfreundliche Oberfläche für Dateioperationen.  
- **Backend:**  
  Das Backend wird mit **Node.js** und dem **Express-Framework** umgesetzt, um eine RESTful API für die Kommunikation mit dem Frontend und der Datenbank bereitzustellen.  
- **Datenbank:**  
  **MySQL** dient als relationale Datenbank, die alle Metadaten zu hochgeladenen Dateien speichert. Die Datenbank wird in Docker-Containern betrieben, was Flexibilität und Portabilität gewährleistet.  
- **File Storage:**  
  Je nach Deployment-Modell wird der Speicherort der Dateien variiert:  
  - **Public Cloud:** Azure Blob Storage.  
  - **Private Cloud:** Nextcloud auf einem Raspberry Pi.  
  - **Hybrid Cloud:** Kombination aus Azure und Nextcloud.  

### **Containerisierung**

Die gesamte Anwendung wird mit **Docker** containerisiert. Für die lokale Entwicklung und Tests kommt **Docker Compose** zum Einsatz. Dies bietet folgende Vorteile:  
- Konsistente Entwicklungsumgebung.  
- Portabilität zwischen Cloud-Umgebungen.  
- Reduzierter Konfigurationsaufwand bei Deployments.  

---

## **Deployment-Strategien**

### **Public Cloud Deployment (Microsoft Azure)**

In der Public Cloud wird die Webapp vollständig auf **Microsoft Azure** bereitgestellt. Dabei werden folgende Dienste genutzt:  
- **Azure App Service**: Hosting für Frontend und Backend.  
- **Azure Database for MySQL**: Datenbank für Metadaten.  
- **Azure Blob Storage**: Speicherung der Dateien.  

### **Private Cloud Deployment (Raspberry Pi mit Nextcloud)**

In der Private Cloud wird die Anwendung auf einem **Raspberry Pi** betrieben. Die Infrastruktur umfasst:  
- **Docker-Container** für Frontend, Backend und Datenbank.  
- **Nextcloud** für Dateioperationen und Speicherverwaltung.  

### **Hybrid Cloud Deployment**

Die Hybrid-Cloud-Infrastruktur kombiniert die Stärken beider Welten:  
- **Frontend:** Gehostet auf Azure App Service.  
- **Backend:** Betrieb auf dem Raspberry Pi.  
- **Datenbank:** Azure Database for MySQL.  
- **File Storage:** Nextcloud auf dem Raspberry Pi.  

---

## **Vergleich und Analyse**

Die drei Deployment-Modelle werden anhand der folgenden Metriken analysiert:  
1. **Kosten:** Vergleich der laufenden Kosten zwischen Azure und der Raspberry-Pi-Infrastruktur.  
2. **Performance:** Messung von Antwortzeiten, Ladezeiten und Dateiübertragungsgeschwindigkeiten.  
3. **Sicherheit:** Bewertung von Zugriffskontrollen, Datenverschlüsselung und Integrität.  
4. **Skalierbarkeit:** Belastungstests zur Analyse der maximalen Kapazität und Verfügbarkeit.  

---

## **Projektzeitplan**

### **Phase 1: Konzeption und Planung (KW 50–51)**

- Definition des Funktionsumfangs der Webapp.  
- Erstellung von Mockups und Festlegung der Architektur.  
- Beschaffung und Konfiguration der Infrastruktur (Azure-Konto, Raspberry Pi).  

### **Phase 2: Entwicklung der Webapp (KW 52–02)**

- Implementierung von Frontend, Backend und Datenbank.  
- Testen der Anwendung in einer lokalen Umgebung mit Docker Compose.  

### **Phase 3: Deployment der Cloud-Modelle (KW 03–05)**

- Deployment in Public, Private und Hybrid Cloud.  
- Integration der spezifischen Cloud-Dienste.  

### **Phase 4: Vergleich und Analyse (KW 05–06)**

- Durchführung von Tests und Erhebung der Metriken.  
- Analyse der Ergebnisse und Ableitung von Empfehlungen.  

### **Phase 5: Dokumentation und Abgabe (KW 06–07)**

- Erstellung des Projektberichts mit umfassender Analyse.  
- Aufbereitung eines Screencast-Videos zur Demonstration.  
- Abgabe aller Artefakte bis **7. Februar 2025, 18:00 Uhr**.  

---

Dieses Projekt vereint moderne Ansätze aus der Cloud- und Container-Technologie mit einer praxisorientierten Analyse und liefert wertvolle Einblicke in den Einsatz von Public, Private und Hybrid Cloud für reale Anwendungen.