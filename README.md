# XDJ-AZ: rekordbox LINK EXPORT über Ethernet funktioniert nicht

**Autor: Spicy Beef Szechuan**

## Problem

rekordbox auf einem PC erkannte den XDJ-AZ über Ethernet nicht. Beide Geräte waren per Kabel im selben Netzwerk. Gleichzeitig war das interne WLAN des XDJ-AZ mit einem anderen Netzwerk verbunden.

## Lösung

1. Das interne WLAN am XDJ-AZ ausschalten.
2. Den XDJ-AZ und den PC per Ethernet mit demselben Netzwerk verbinden.
3. In rekordbox den LINK EXPORT erneut versuchen.

Nach dem Ausschalten des WLANs funktionierte die Verbindung in unserem Fall. Eine manuelle IP-Verknüpfung in rekordbox war für diese Lösung nicht erforderlich.

AlphaTheta weist in der [XDJ-AZ-Anleitung](https://downloads.support.alphatheta.com/manuals/all-in-one-dj-systems/XDJ-AZ/html/de/000COV_de/Anschl%C3%BCsse_%28Grundlegende_Methoden%29/Anschl%C3%BCsse_%28Grundlegende_Methoden%29.htm) darauf hin, dass LINK EXPORT über LAN oder USB nicht verfügbar ist, während das interne WLAN des Geräts verwendet wird.
