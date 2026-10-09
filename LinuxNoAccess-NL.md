## Beperkte of geen toegang tot een Linux-systeem
Als toegang tot het Linux-systeem niet mogelijk is (omdat de machine niet opstart, er geen inloggegevens beschikbaar zijn of de host om een andere reden ontoegankelijk is), is de acquisitiewerkwijze in feite gelijk aan de werkwijze die is beschreven in sectie [5.ii. Geen toegang](WindowsNoAccess-NL)

Dezelfde kernstappen zijn van toepassing:
* Verwijder de schijf uit het doelsysteem.
* Sluit deze aan op het engineering-werkstation met de juiste adapters (SATA, NVMe, SAS, enz.).
* Maak een volledige schijfimage van het apparaat met de tools en procedures die zijn beschreven in sectie [5.ii. Geen toegang](WindowsNoAccess-NL) ([FTK Imager](WindowsDisk-NL) of een gelijkwaardige Linux-acquisitietool, zoals [dd](LinuxDiskdd-NL)).

Voer zo nodig offline, bestandsgebaseerde triage uit.
Linux-schijven kunnen worden geïmaged op een Windows-engineering-werkstation (met [FTK Imager](WindowsDisk-NL)) of op een Linux-werkstation (met [dd](LinuxDiskdd-NL)). De werkwijze blijft hetzelfde.
