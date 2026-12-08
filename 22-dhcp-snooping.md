# Kapitel 3: DHCP Snooping gegen einen Rogue-DHCP-Server

## Ziel

Einen eingeschleusten DHCP-Server in VLAN 10 nachstellen und auf dem Access-Switch mit DHCP Snooping abwehren. Das ist die Verteidigung zu meinem Rogue-DHCP-Angriff im Homelab.

## Begriffe

- **Trusted Port:** Auf ihm dürfen DHCP-Server-Nachrichten (OFFER, ACK, NAK) eintreffen. Auf **untrusted** Ports verwirft der Switch sie. Client-Nachrichten (DISCOVER, REQUEST) passieren auch dort.
- **Binding-Tabelle:** Der Switch merkt sich pro Lease MAC, IP, VLAN und Port. Spätere Funktionen (DAI, Kapitel 4) nutzen sie.

## Aufbau

Zusätzlich zum Grundaufbau: ein zweiter Server-PT in VLAN 10 als Angreifer mit eigenem DHCP-Pool (Bereich ab 192.168.10.200, Gateway 192.168.10.254, DNS 6.6.6.6).

## Vorher: Der Angriff funktioniert

```
C:\>ipconfig /renew

   IP Address......................: 192.168.10.200
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: 192.168.10.254
   DNS Server......................: 6.6.6.6
```

Der Client bekommt Adresse, Gateway und DNS vom Angreifer. Das Gateway ist der eigentliche Schaden: Der Angreifer lenkt den Verkehr um (Man-in-the-Middle).

## Konfiguration (L2-Switch)

```
ip dhcp snooping
ip dhcp snooping vlan 10

interface <Port Richtung Server/Uplink>
 ip dhcp snooping trust
```

## Fehlersuche: „DHCP fail“

Nach dem Einschalten bekam der Client zunächst keine Adresse. Zu diesem Zeitpunkt war nur Fa0/3 trusted:

```
Switch#show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
10
Insertion of option 82 is enabled
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled
Interface                  Trusted    Rate limit (pps)
-----------------------    -------    ----------------
FastEthernet0/3            yes        unlimited
```

**Ursache:** Der Weg des legitimen OFFER führt vom Server in VLAN 20 zum Relay (L3-Switch) und von dort zurück zum Client. Es tritt am **Uplink** zum L3-Switch in den L2-Switch ein. Der Uplink war untrusted, also verwarf der Switch das echte OFFER.

**Fix:** Auch den Uplink als trusted setzen.

## Nachher

Der Client bekommt wieder eine Adresse im .200-Bereich, aber mit dem DNS des **echten** Servers (8.8.8.8). Damit ist belegt, dass der echte Server antwortet und die OFFERs des Angreifers verworfen werden.

Hinweis: Dass der Packet-Tracer-Server bei jedem Renew die nächste Adresse vergibt und im .200-Bereich bleibt, ist vermutlich eine Eigenheit der Simulation und kein Konfigurationsfehler.

## Befund

- **Der Uplink muss trusted sein**, obwohl dort kein Angreifer hängt, weil das legitime OFFER des Relays dort ankommt.
- **Trust ist die Schwachstelle.** Würde ein Angreifer an einem trusted Port einen Server einschleusen, ginge das OFFER durch und DHCP Snooping wäre wirkungslos. Trusted Ports gehören nur Richtung Infrastruktur, die ich kontrolliere.
- **Option 82:** Der Switch hat die Option 82 eingefügt. In Netzen mit Snooping-Switch und separatem Relay ist das ein bekannter Stolperstein. Hier hat es nicht gestört, in der Praxis ist es ein Prüfpunkt.
- Die Binding-Tabelle (`show ip dhcp snooping binding`) ist die Grundlage für DAI.
