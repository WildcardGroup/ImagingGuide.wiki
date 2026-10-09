## Een triage verzamelen met KAPE van een verwijderde Windows-schijf
Het maken van een triage-image van een ontoegankelijk systeem is ook mogelijk met het engineering-station en de juiste schijfadapters. Controleer na het aansluiten van de schijf op het engineering-station of u het volume op de schijf kunt zien en noteer de stationsletter waaronder het is gemount.

Pas vervolgens het bestand _kape.cli aan, of start KAPE met een handmatig commando en wijzig daarbij:

```shell
--tsource MOUNTED_DRIVE_LETTER:
```

zodat dit overeenkomt met de juiste stationsletter waaronder de schijf is gemount. De rest van het commando kan worden uitgevoerd zoals beschreven in sectie [5.1.c. Triage](WindowsTriage-NL).
