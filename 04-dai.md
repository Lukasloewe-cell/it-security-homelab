# Kapitel 4: Dynamic ARP Inspection (DAI)

## Ziel

ARP-Spoofing auf dem Access-Switch abwehren. DAI prüft jede ARP-Nachricht auf einem untrusted Port gegen die DHCP-Snooping-Binding-Tabelle (Kapitel 3): Passt die Kombination aus IP, MAC und Port nicht zu dem, was der Switch beim DHCP gesehen hat, wird die Nachricht verworfen.

Das ist die Gegenmaßnahme zu meiner ARP-Poisoning-Übung im Homelab.

## Konfiguration (L2-Switch)

```
ip arp inspection vlan 10

interface <Uplink / vertrauter Port>
 ip arp inspection trust
```

DAI-Trust ist eine **eigene** Einstellung. Er folgt nicht automatisch aus dem DHCP-Snooping-Trust. Die ARP-Antworten des Gateways kommen über den Uplink, deshalb muss er DAI-trusted sein.

## Fehler: DAI auf dem falschen VLAN

Meine erste Konfiguration lautete `ip arp inspection vlan 1`. Die Clients liegen aber in VLAN 10, DAI prüfte dort also gar nichts. Dass ein Pc mit fester IP trotzdem nicht pingen konnte, hatte deshalb eine **andere** Ursache als DAI.

**Lehre:** Erst prüfen, ob die Funktion auf dem Ziel-VLAN aktiv ist, dann testen. Eine Konfiguration, die am falschen Objekt hängt, liefert Testergebnisse, die plausibel aussehen und trotzdem nichts beweisen.

## Test nach der Korrektur

| Gerät | Ergebnis |
|-------|----------|
| PC1 (DHCP) | pingt Gateway und PC2 |
| PC mit fester IP in VLAN 10 | pingt nicht |

Der Pc mit fester IP hat sich nie per DHCP gemeldet und steht daher nicht in der Binding-Tabelle. Seine ARP-Nachrichten kommen von einer IP/MAC-Kombination, die der Switch nicht kennt, und werden verworfen. Der Switch kann ein legitimes Gerät mit fester IP nicht von einem Angreifer unterscheiden, der sich eine IP ausdenkt.

## Lösungsansätze für Geräte mit fester IP

1. **Port DAI-trusted setzen.** Schnell, aber der Port wird nicht mehr geprüft. Vertretbar für einen kontrollierten Server-Port, nicht für Arbeitsplatz-Ports.
2. **Gerät in die Prüfung aufnehmen:** über eine **ARP-ACL** (Liste erlaubter IP/MAC-Paare, an DAI gehängt) oder einen statischen Eintrag in der Binding-Tabelle. Sauberer, weil der Port weiter geprüft wird.

**Status:** Ansatz 2 habe ich in Packet Tracer noch nicht umgesetzt. Offen.

## Befund

- DAI hängt an der Binding-Tabelle. Ohne DHCP Snooping gibt es nichts, wogegen geprüft werden kann.
- Geräte mit fester IP (Server, Drucker) sind der typische Praxisfall, der bei DAI geplant werden muss.
- DAI hätte meine gefälschten ARP-Pakete aus der Homelab-Übung verworfen, weil die IP/MAC-Kombination nicht zur Binding-Tabelle passt.
