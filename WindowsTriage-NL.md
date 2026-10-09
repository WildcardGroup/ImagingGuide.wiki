## Een triage verzamelen van een Windows-systeem met KAPE

### Stappenplan
1. Download de tool voor een [regulier apparaat](https://github.com/WildcardGroup/KAPE/raw/refs/heads/main/KAPE%20WildcardGroup%20-%20Standard.zip)  
Download de tool voor een [server en een uitgebreide collectie](https://github.com/WildcardGroup/KAPE/raw/refs/heads/main/KAPE%20WildcardGroup%20-%20Server%20L.zip)  
Download de tool voor een [server en een minimale collectie](https://github.com/WildcardGroup/KAPE/raw/refs/heads/main/KAPE%20WildcardGroup%20-%20Server%20XS.zip)

2. Plaats het ZIP-bestand op de machine en pak het uit
3. Open _PowerShell_ als gebruiker met verhoogde rechten (Administrator) en voer kape.exe uit voor een offline collectie.  
Deze instructies staan ook in het ZIP-bestand dat u zojuist hebt gedownload.
    1. ⚠️Let op: als de machine nog internettoegang heeft, krijgt u mogelijk een aangepast __kape.cli_-bestand en/of het uit te voeren commando, zodat de resultaten automatisch worden geüpload.
4. Het resulterende ZIP-bestand heeft de hostnaam als naam en staat in een submap van C:\WildcardGroup met de verzameldatum als naam (dag en maand, bijv. 0910 voor 9 oktober)
5. [Upload](Upload-NL) de mappen in C:\WildcardGroup als dit niet automatisch is gebeurd

***

Triage-images kunnen worden gebruikt om snel de ernst van het incident in te schatten en prioriteiten te stellen in de response. Bij het maken van een triage-image worden doorgaans gespecialiseerde tools gebruikt om een subset van artefacten te verzamelen die per volume de meeste resultaten opleveren. Voor Windows-hosts heeft Wildcard Group gekozen voor KAPE, omdat de te verzamelen targets in hoge mate aanpasbaar zijn. Naast de gerichte collectie kan KAPE ook een set tools op de machines uitvoeren, wat decentrale verwerkingskracht oplevert. Kape kan handmatig op elke doelhost worden uitgevoerd of met een script vanaf een centrale locatie worden uitgerold, afhankelijk van welke tools voor softwaredistributie tijdens een incident beschikbaar zijn.

![Inhoud KAPE-map](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/KAPE_Folder_Contents.png)

Een typische Kape-map ziet eruit zoals in de afbeelding hierboven en bevat:
- Een map Module met aangepaste tools om decentrale scans uit te voeren.
- Een map Target met de instellingen voor de artefactcollectie.
- Een bestand "_kape.cli". Dit is een optioneel bestand met een set command line-argumenten die worden ingelezen wanneer kape.exe wordt uitgevoerd. Na de eerste uitvoering wordt het bestand hernoemd, zodat het niet twee keer wordt gebruikt.
- Het eigenlijke uitvoerbare bestand om de triage-collectie te starten.

Het bestand wordt dan uitgevoerd met de voorbereide argumenten uit het .cli-bestand. U kunt kape.exe ook starten vanuit een terminal met verhoogde rechten (PowerShell of command line)<sup>[1](#footnote1)</sup>. Een andere mogelijkheid is de triage-collectie te starten door met de rechtermuisknop op kape.exe te klikken en het als administrator uit te voeren<sup>[1](#footnote1)</sup>. Als het .cli-bestand niet beschikbaar is, kunnen de argumenten direct in de gekozen shell met verhoogde rechten worden opgegeven.

Laten we enkele mogelijke command lines bekijken.

De eerste is de command line die wordt gebruikt voor een WildcardGroup_L-triage. Dit is een passief collectiescript dat de artefacten verzamelt die in WildcardGroup_L zijn gespecificeerd en deze als zipbestand met de hostnaam als naam uploadt naar een specifieke Amazon S3-bucket. Hiervoor is een actieve internetverbinding vanaf die machine vereist.
```shell
--tsource C: --tdest C:\WildcardGroup\%d%m --tflush --target !WildcardGroup_L --vss \
--s3r S3-REGION --s3p spAmazonS3 --s3b S3-BUCKET-NAME \
--s3k S3-UPLOAD-KEY-ID --s3s S3-UPLOAD-KEY --zip $env:COMPUTERNAME
```
Een tweede command line is bedoeld voor een kleinere collectie met een decentraal scanonderdeel. Deze onderdelen heten modules. Dit actieve script verzamelt bewijsmateriaal, voert modules uit<sup>[2](#footnote2)</sup> en uploadt het verzamelde bewijsmateriaal samen met de uitvoer van de modules naar een S3-bucket.
```shell
--tsource C: --tdest C:\WildcardGroup\%d%m --tflush --target !WildcardGroup_XS --vss \
--msource C: --mdest C:\WildcardGroup\%d%m --zm true --module chainsaw_A,hayabusa_L,hayabusa_M,hayabusa_Sigma,loki_yara \
 --s3r S3-REGION --s3p spAmazonS3 --s3b S3-BUCKET-NAME --s3k S3-UPLOAD-KEY-ID --s3s S3-UPLOAD-KEY
```
Een laatste voorbeeld laat zien hoe u een lokale passieve collectie maakt en deze lokaal als zipbestand opslaat in de map C:\WildcardGroup. Deze moet daarna handmatig naar een S3-bucket worden geüpload. Dit is dezelfde command line als in het _kape.cli-bestand van het Server L-pakket.
```shell
--tsource C: --tdest C:\WildcardGroup\%d%m --tflush --target !WildcardGroup_L --zip $env:COMPUTERNAME
```
`--tflush` maakt de doelmap leeg voordat de collectie start. Omdat de map naar de datum is genoemd, overschrijft een tweede uitvoering van KAPE op dezelfde dag de eerste collectie.

Raadpleeg de pagina [Uploaden](Upload-NL) om de resulterende bestanden handmatig vanaf een andere machine te uploaden.

Als u een commando zoals een van de eerste twee gebruikt, hoeft u achteraf geen bestanden naar Wildcard Group te uploaden, omdat de data dan al naar de betreffende bucket is geüpload. Als er een lokale collectie is gemaakt, bijvoorbeeld omdat een systeem geïsoleerd of air-gapped is, moet het zipbestand naar een engineering-station worden overgebracht en daarna handmatig worden geüpload.

### Aangepaste KAPE-pakketten
* [WildcardGroup_L](https://github.com/WildcardGroup/KAPE/blob/main/KAPE%20WildcardGroup%20-%20Server%20L.zip)
* [WildcardGroup_XS](https://github.com/WildcardGroup/KAPE/blob/main/KAPE%20WildcardGroup%20-%20Server%20XS.zip)


***

<sup><a name="footnote1">1</a></sup>: De omgevingsvariabele wordt in dit geval niet goed ingelezen. Als u de uitgeschreven command line gebruikt, vervang dan het argument --zip $env:COMPUTERNAME door --zip %COMPUTERNAME% als u cmd gebruikt  
<sup><a name="footnote2">2</a></sup>: De modules zijn hier drie Sigma-scans en een YARA-scan.
