# Kapitel 2: DHCP-Relay

## Ziel

Der DHCP-Server steht in VLAN 20 (192.168.20.20). Die Clients in VLAN 10 sollen trotzdem ihre Adresse per DHCP bekommen.

## Problem

Ein DHCP-DISCOVER ist ein Broadcast und bleibt in seiner Broadcast-Domäne. Ohne Hilfe erreicht er den Server in einem anderen VLAN nicht.

## Lösung: Relay auf dem SVI der Client-Seite

```
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.20.20
 no shutdown
```

Der Befehl steht auf dem SVI des VLANs, in dem die **Clients** liegen, und zeigt auf den **Server**. Das SVI von VLAN 20 braucht ihn nicht, weil der Server dort im selben VLAN liegt.

Der Server hat einen Pool für 192.168.10.0/24 und einen für 192.168.20.0/24. Die Adresse des Servers ist statisch.

## Ablauf (DORA über den Relay)

1. Client sendet **DISCOVER** als Broadcast (Quelle 0.0.0.0, Ziel 255.255.255.255).
2. Der L3-Switch greift ihn über `ip helper-address` auf und sendet ihn als **Unicast** an 192.168.20.20. Im Feld **giaddr** (Gateway IP Address) steht seine eigene Adresse in VLAN 10, also 192.168.10.1.
3. Der Server liest giaddr, erkennt das Subnetz des Clients und wählt den passenden Pool.
4. **OFFER** geht an giaddr (den Relay), der Relay leitet es an den Client weiter.
5. **REQUEST** und **ACK** laufen genauso über den Relay.

## Befund

- **giaddr ist der Schlüssel.** Es sagt dem Server, aus welchem Pool er vergeben soll, und wohin die Antwort geht. Die Quelladresse 0.0.0.0 des Clients verrät es nicht.
- **Ohne passenden Pool kein OFFER.** Hat der Server keinen Pool für das Subnetz aus giaddr, antwortet er nicht, und der Client fällt auf eine APIPA-Adresse (169.254.x.x) zurück. Eine Adresse aus einem fremden Pool wäre für den Client auch unbrauchbar, da sie nicht zu seinem Gateway passt. Hinweis: Der Packet-Tracer-Server hat einen Standard-Pool und kann sich in Randfällen eigenwillig verhalten.
- Das Tag des VLANs hat mit dem Rückweg nichts zu tun. Der Server hängt an einem Access-Port, dort laufen die Frames ohne Tag.

## Verifikation

- Client in VLAN 10 bekommt Adresse, Maske, Gateway (192.168.10.1) und DNS per DHCP.
- Ping vom Client in VLAN 10 zu einem Gerät in VLAN 20.

## Hinweis aus der Praxis

Feste Server-Adressen (z. B. 192.168.20.20) sollten aus dem Pool ausgeschlossen werden, sonst kann der Pool die Adresse an einen Client vergeben und es entsteht ein Adresskonflikt.
