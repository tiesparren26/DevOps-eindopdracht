# DevOps Eindopdracht – Technische Uitwerking

**Naam:** Ties Parren  
**Klas:** RM5EIE34ICT02  
**Docent:** Raymond Marx  
**Datum:** 28-5-2026  

---

# Inhoudsopgave

1. Inleiding  
2. Plan van aanpak  
   - 2.1 Planning  
   - 2.2 Backlog  
3. Netwerkconfiguratie  
   - 3.1 Basisconfiguratie  
   - 3.2 VLAN-configuratie  
   - 3.3 DHCP en Routing  
   - 3.4 Firewall en NAT  
   - 3.5 Loopbacks klanten  
   - 3.6 Configuratiebeheer  
4. Linux Server – Raspberry Pi  
   - 4.1 Installatie  
   - 4.2 Netwerkconfiguratie  
   - 4.3 SSH-configuratie  
   - 4.4 Hardening  
5. Docker  
   - 5.1 Installatie  
   - 5.2 Test container  
6. osTicket  
   - 6.1 Docker Compose  
   - 6.2 Container deployment  
   - 6.3 Webinterface  
   - 6.4 Testen  
7. Ansible  
   - 7.1 Installatie  
   - 7.2 Inventory  
   - 7.3 Ping test  
8. Automatisering  
   - 8.1 YAML-configuratie  
   - 8.2 Playbook uitvoering  
   - 8.3 Gebruikersbeheer  
9. Git & DevOps  
   - 9.1 Git-installatie  
   - 9.2 Repository  
   - 9.3 Workflow  
10. Eindcontrole  
11. Reflectie  
12. Bijlagen  

---

# 1. Inleiding

Voor deze eindopdracht heb ik een DevOps-omgeving opgezet in een fysieke opstelling. Het doel van deze opdracht is om een systeem te bouwen dat overzichtelijk is, makkelijk te beheren en later ook opgeschaald kan worden.  

De omgeving bestaat uit een MikroTik-router en twee Raspberry Pi’s. De MikroTik gebruik ik om het netwerk in te richten met VLAN’s, DHCP en firewallregels. Eén Raspberry Pi gebruik ik als Linux-server en de andere gebruik ik voor Ansible en Git. Ook heb ik Docker gebruikt om applicaties te draaien, zoals het ticketsysteem osTicket.  

In deze opdracht speelt automatisering een grote rol. Met behulp van Ansible kan ik automatisch dingen instellen op de server, zoals het aanmaken van gebruikers. Met Git beheer ik mijn configuraties en kan ik wijzigingen makkelijk bijhouden.  

In dit document leg ik stap voor stap uit hoe ik deze omgeving heb opgebouwd en geconfigureerd.

---

# 2. Plan van aanpak

## 2.1 Planning

## 2.2 Backlog

---

# 3. Netwerkconfiguratie

## 3.1 Basisconfiguratie

### 3.1 Basisconfiguratie

#### Stap 1: Installeren van stekkerdoos in het rack

In deze stap heb ik een stekkerdoos gemonteerd in het rack. Hiervoor heb ik gebruik gemaakt van cage nuts en bijbehorende schroeven. De cage nuts heb ik eerst in de vierkante gaten van het rack geplaatst, waarna ik de stekkerdoos op de juiste positie heb gehouden en heb vastgeschroefd.

De stekkerdoos zorgt ervoor dat ik meerdere apparaten, zoals de MikroTik-router en de Raspberry Pi’s, van stroom kan voorzien vanuit één centraal punt.










#### Stap 2: Aansluiten van de stroomvoorziening

Na het monteren heb ik de stekkerdoos aangesloten op het stroomnetwerk. Dit heb ik gedaan door de stekker van de stekkerdoos in een stopcontact te steken.

Door deze stap uit te voeren, zorg ik ervoor dat alle apparaten in het rack van stroom voorzien kunnen worden. Dit is noodzakelijk voordat ik verdere configuraties kan uitvoeren.




#### Stap 3: Aansluiten en controleren van de MikroTik-router

In deze stap heb ik de MikroTik-router aangesloten op de stekkerdoos. Hiervoor heb ik de voedingskabel in de router geplaatst en vervolgens aangesloten op de stekkerdoos.

Daarnaast heb ik de kabel netjes langs de zijkant van het rack weggewerkt en vastgezet met een tie-wrap. Dit zorgt ervoor dat de kabel niet in de weg zit en het geheel overzichtelijk blijft.

Na het aansluiten heb ik gecontroleerd of de router correct werkte door te kijken naar de statuslampjes. Brandende lampjes geven aan dat de router succesvol is opgestart.

images/mikrotik_stroom.jpg


## 3.2 VLAN-configuratie

## 3.3 DHCP en Routing

## 3.4 Firewall en NAT

## 3.5 Loopbacks klanten

## 3.6 Configuratiebeheer

---

# 4. Linux Server – Raspberry Pi

## 4.1 Installatie

### Stap 1: Aansluiten van Raspberry Pi’s

## 4.2 Netwerkconfiguratie

## 4.3 SSH-configuratie

## 4.4 Hardening

---

# 5. Docker

## 5.1 Installatie

## 5.2 Test container

---

# 6. osTicket

## 6.1 Docker Compose

## 6.2 Container deployment

## 6.3 Webinterface

## 6.4 Testen

---

# 7. Ansible

## 7.1 Installatie

## 7.2 Inventory

## 7.3 Ping test

---

# 8. Automatisering

## 8.1 YAML-configuratie

## 8.2 Playbook uitvoering

## 8.3 Gebruikersbeheer

---

# 9. Git & DevOps

## 9.1 Git-installatie

## 9.2 Repository

## 9.3 Workflow

---

# 10. Eindcontrole

---

# 11. Reflectie

---

# 12. Bijlagen
