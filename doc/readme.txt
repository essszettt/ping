____/\\\\\\\\\\\\\____/\\\\\\\\\\\__/\\\\\_____/\\\_____/\\\\\\\\\\\\___
 ___\/\\\/////////\\\_\/////\\\///__\/\\\\\\___\/\\\___/\\\//////////____
  ___\/\\\_______\/\\\_____\/\\\_____\/\\\/\\\__\/\\\__/\\\_______________
   ___\/\\\\\\\\\\\\\/______\/\\\_____\/\\\//\\\_\/\\\_\/\\\____/\\\\\\\___
    ___\/\\\/////////________\/\\\_____\/\\\\//\\\\/\\\_\/\\\___\/////\\\___
     ___\/\\\_________________\/\\\_____\/\\\_\//\\\/\\\_\/\\\_______\/\\\___
      ___\/\\\_________________\/\\\_____\/\\\__\//\\\\\\_\/\\\_______\/\\\___
       ___\/\\\______________/\\\\\\\\\\\_\/\\\___\//\\\\\_\//\\\\\\\\\\\\/____
        ___\///______________\///////////__\///_____\/////___\////////////______


Anwendung, um Verfügbarkeit von Rechnern über Ethernet zu prüfen (ICMP-PING).

Diese Anwendung verwendet das Kommando "AT+PING" des ESP8266, um einzelne PINGs
über Ethernet/WiFi zu senden.

Falls nicht anders angegeben, werden fünf einzelne PINGs an den Zielrechner
gesendet. Über die Option "c" ("count") kann die Anzahl der auszuführenden PINGs
angegeben werden. Wird "0" als Wert übergeben, erfolgen die PINGs in einer
Schleife, die manuell abgebrochen werden muß (CAPS+C, CAPS+Q, BREAK).

ACHTUNG: Die Baudrate der Schnittstelle zur Kommunikation mit dem ESP8266 muß
         auf "115200 bit/s" gesetzt sein (default).

________________________________________________________________________________
HILFE

PING host [-c x][-i x][-q][-h|-v|-V]

  host         Adresse des zu prüfenden Rechners
  -c[ount]     Anzahl der auszuführenden PINGs
  -i[nterval]  Pause zwischen einzelnen PINGs in [ms]
  -q[uiet]     Keine Ausgabe von Statusinformationen
  -h[elp]      Ausgabe dieser Hilfe
  -v[ersion]   Ausgabe der Versionsinformation
  -V[ersion]   Ausgabe der erweiterten Versionsinformation des ESP8266

________________________________________________________________________________
RÜCKGABEWERTE

 0 - OK        Zielrechner hat geantwortet; PINGs erfolgreich
31 - TIMEOUT   Zielrechner hat nicht geantwortet / konnte nicht angepingt werden

________________________________________________________________________________
VERSIONSGESCHICHTE

0.0.4   Erster öffentlicher Stand zum Test
0.0.7   Timeout-Erkennung hinzugefügt; manuellen Abbruch korrigiert
0.0.8   Einige interne Fehler korrigiert; einige Optimierungen
0.0.9   Verwendung der "libzxn" als statische Bibliothek
0.0.10  Einige Timeouts bei der UART-Kommunikation korrigiert
        (auf MAME ohne ESP8266 getestet)
0.0.11  Verwendung der neuen Bibliothek "libdrv" für UART & ESP
0.1.0   Unterstützung für NextZXOS 2.10; Unterstützung für z88dk 2.5; Test auf
        Verfügbarkeit des ESP8266 korrigiert
0.1.1   Suche nach dem ESP8266 fuer erweiterte Infos korrigiert

________________________________________________________________________________
Stefan Zell, 29.12.2026
