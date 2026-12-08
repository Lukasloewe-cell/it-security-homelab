# Kapitel 5: Port Security

## Ziel

Auf dem Access-Port von PC1 (Fa0/1) soll nur ein Gerät zugelassen sein. Die erste gesehene MAC wird gelernt (Sticky) und soll auch nach einem Neustart bekannt sein. Port Security schützt vor MAC-Flooding (Überlaufen der CAM-Tabelle) und vor unerlaubt eingesteckten Geräten.

## Begriffe

- **Sticky:** Der Switch lernt die erste MAC dynamisch und schreibt sie als Eintrag in die Konfiguration. Zum Erhalt nach einem Neustart muss die Konfiguration gespeichert werden.
- **Violation-Modi:**
  - **Protect:** unbekannte Frames verwerfen, ohne Meldung, Port bleibt aktiv.
  - **Restrict:** Frames verwerfen, Meldung und Zähler, Port bleibt aktiv.
  - **Shutdown:** Port wird `err-disabled` und muss manuell wieder aktiviert werden.

## Konfiguration

```
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

Port Security funktioniert nur auf einem fest als Access-Port gesetzten Port. Die Reihenfolge bei der Aktivierung: Port Security einschalten, Maximum, Sticky, Violation-Modus.

## Beobachtung: Maximum 1, aber 2 MACs

Der Port zeigte zwei gelernte Adressen, obwohl das Maximum auf 1 stand und der Violation-Zähler auf 0:

```
Switch#show port-security interface fa0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 2
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 2
Last Source Address:Vlan   : 000B.BEE6.AD33:10
Security Violation Count   : 0
```

Auf echter Hardware würde die zweite MAC eine Violation auslösen. Plausible Erklärungen sind die Reihenfolge der Aktivierung oder eine Grenze der Simulation. Ein sauberer Neustart des Tests (nur PC1 angesteckt, Sticky neu gelernt) ist bei mir an der Umgebung gescheitert: Der Befehl `clear port-security sticky` wird von Packet Tracer nicht erkannt.

**Einordnung:** Konfiguration und Zweck sind korrekt, das Durchsetzen der Grenze konnte ich in Packet Tracer nicht bestätigen. Ich dokumentiere das als **Simulationsgrenze** und behaupte kein Verhalten, das ich nicht gesehen habe.

## Zurücksetzen (funktioniert in Packet Tracer)

Auch nach `no switchport port-security` blieben die Sticky-Einträge in der Konfiguration stehen:

```
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 000B.BEE6.AD33
 switchport port-security mac-address sticky 0090.0C11.1E73
```

Sie müssen einzeln entfernt werden, zuerst die Adressen, dann der Sticky-Modus:

```
interface fa0/1
 no switchport port-security mac-address sticky 000B.BEE6.AD33
 no switchport port-security mac-address sticky 0090.0C11.1E73
 no switchport port-security mac-address sticky
 shutdown
 no shutdown
```

Danach enthält die Konfiguration nur noch `switchport access vlan 10` und `switchport mode access`, und PC1 pingt wieder.

## Wahl des Violation-Modus

- **Büro:** `shutdown` ist sinnvoll. Ein unbekanntes Gerät am Arbeitsplatz soll den Port sperren und eine Meldung beim IT-Team auslösen.
- **Bereiche mit häufigem Gerätewechsel** (z. B. Prüfstand-Teams): `shutdown` würde ständig Ports sperren und Tickets erzeugen. `restrict` ist praktischer: Der Port bleibt aktiv, unbekannte Frames werden verworfen und gezählt. Der Preis ist, dass niemand aktiv benachrichtigt wird, wenn man den Zähler nicht überwacht.

## Befund

- Port Security schützt vor MAC-Flooding und unerlaubten Geräten, nicht vor ARP- oder DHCP-Angriffen. Dafür sind DAI und DHCP Snooping da.
- Die Wahl des Violation-Modus ist ein Abwägen zwischen Sicherheit und Betrieb.
- Simulationsgrenzen gehören in die Doku: Ein Test, den die Umgebung nicht abbilden kann, ist kein Beleg.
