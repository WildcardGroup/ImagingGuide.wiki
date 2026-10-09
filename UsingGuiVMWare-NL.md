## Een snapshot maken van een VMWare-VM via de GUI
1.	Open de VMware vSphere Client en maak verbinding met uw ESX-server.
2.	Selecteer de virtuele machine waarvan u een snapshot wilt maken.
3.	Ga naar het tabblad "Summary" van de geselecteerde virtuele machine.
4.	Klik op "Create Snapshot" onder het gedeelte "Commands".
5.	Voer in het venster "Create Snapshot" een naam en beschrijving voor de snapshot in (bijv. "infected").
6.	Geef aan of u de geheugentoestand van de virtuele machine in de snapshot wilt opnemen. (Wildcard Group heeft dit nodig voor een geheugenanalyse)
7.	Geef aan of u het bestandssysteem van de virtuele machine wilt quiescen voordat de snapshot wordt gemaakt. Dit wordt aanbevolen voor virtuele machines met Windows.
8.	Klik op "OK" om de snapshot te maken.
9.	Wacht tot het maken van de snapshot is voltooid. Dit kan even duren, afhankelijk van de grootte van de schijf van de virtuele machine.

Zodra de snapshot is gemaakt, kunt u deze gebruiken als back-up van de virtuele machine op dat tijdstip. Een snapshot van een geïnfecteerde toestand kan zeer nuttig blijken voor latere analyse.

Hoewel de basisstappen vergelijkbaar zijn, kunnen het proces en de gebruikersinterface voor het maken van snapshots verschillen tussen ESX en VMware Workstation. Bij VM's op ESX moet u bijvoorbeeld mogelijk via de vSphere Client een snapshot maken, terwijl u in VMware Workstation rechtstreeks het menu Snapshot in de applicatie gebruikt. Bovendien zijn sommige geavanceerde functies, zoals het quiescen van het bestandssysteem van de virtuele machine, mogelijk niet beschikbaar in VMware Workstation.
