# Kapitel 1: Layer-3-Switch und SVI

## Ziel

Routing zwischen VLAN 10 und VLAN 20, ohne dass der Verkehr über ein einzelnes Kabel zu einem externen Router läuft. Als Gegenstück diente vorher Router-on-a-Stick (Subinterfaces mit `encapsulation dot1Q`).

## Begriffe

- **SVI (Switch Virtual Interface):** virtuelles Layer-3-Interface pro VLAN. Es trägt die Gateway-Adresse des VLANs.
- **`ip routing`:** schaltet die Routing-Funktion eines Multilayer-Switches ein. Switches haben sie standardmäßig aus, Router haben sie standardmäßig an.

## Konfiguration (L3-Switch)

```
ip routing

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

Das SVI bleibt `down`, solange kein Port im VLAN aktiv ist. Das VLAN muss auf dem L3-Switch existieren.

## Aufbau-Varianten

| Variante | Aufbau | Verhalten |
|----------|--------|-----------|
| 1 | Clients direkt am L3-Switch | Frames verlassen das Gerät nicht, kein Engpass durch eine Kabelstrecke |
| 2 | L2-Access-Switch plus L3-Switch, dazwischen Trunk | Der Uplink trägt den Verkehr zwischen VLANs doppelt (hoch und wieder runter) |

Ich habe Variante 2 gebaut, weil sie dem Unternehmensaufbau entspricht (Access-Switches am Rand, L3 im Kern). Hier muss der Trunk auf beiden Seiten konfiguriert sein, und beide Switches brauchen die VLANs.

## Verifikation

- `show ip interface brief`: `Vlan10` und `Vlan20` auf `up/up`
- Ping von PC1 (VLAN 10) zu PC2 (VLAN 20)

## Befund

- **Der Engpass ist der Weg, nicht der Tag.** Der 802.1Q-Tag kostet 4 Byte pro Frame. Beim Router-on-a-Stick läuft jeder Frame zwischen den VLANs über denselben Link zum Router und zurück. Ein L3-Switch routet intern in Hardware.
- Bei Variante 2 bleibt der Uplink trotzdem der gemeinsame Weg. In der Praxis wird er durch schnelle Links oder EtherChannel entschärft.

## Fehler und Fix

- **Subinterface auf dem Switch:** Der Versuch `interface Gig1/0/1.10` ergab `% Only routers can have sub interfaces in this version.` Beim Multilayer-Switch liegt das Gateway im VLAN (SVI), nicht an einem Port.
