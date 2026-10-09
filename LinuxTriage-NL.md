## Een triage verzamelen van een Linux-systeem
Wanneer er toegang is tot het Linux-systeem en verhoogde rechten kunnen worden verkregen, kan een triage-collectie worden uitgevoerd. Voor Wildcard Group moet deze collectie snel en gestandaardiseerd zijn, en een compacte set waardevolle artefacten opleveren.

Wildcard Group raadt aan om [DFIR Linux Collector (LFC)](LinuxTriageDLC-NL) te gebruiken als primaire triagetool voor Linux-hosts.
Het is een op zichzelf staand script dat het volgende verzamelt:
* Systeeminformatie
* Draaiende processen
* Netwerkverbindingen en sockets
* Gebruikersaccounts en shell-histories
* SSH-sleutels en -configuraties
* Logs (syslog, auth-logs, journal)
* Browserartefacten (Firefox/Chrome)
* Bestandsmetadata en tijdlijnen
* Optioneel: geheugenacquisitie (via [AVML](LinuxMemoryAVML-NL))

Alle resultaten worden verpakt in een gecomprimeerd archief dat geschikt is om te uploaden.
