## Windows-schijven vastleggen met FTK Imager
1.	Open FTK Imager (als administrator) en klik in het hoofdmenu (File) op de optie "Create Disk Image".

![FTK Imager bron selecteren](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Select_Source.png)

2.	Kies Physical Drive of Logical Drive, afhankelijk van de aanwezigheid van full disk encryption. Als die aanwezig is, maakt een Logical Drive een image van de onversleutelde versie van het volume in plaats van het versleutelde deel. Het is dan niet nodig om de versleutelingsmethode en herstelsleutels door te geven.
3.	Selecteer de fysieke schijf (of het logische volume) waarvan u een image wilt maken. Wildcard Group wil altijd een kopie van het volume/de schijf met het besturingssysteem van het systeem.

![FTK Imager schijf selecteren](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Select_Drive.png)

4.	Klik op Finish (dit is niet het einde van het proces, alleen van de bronselectie)
5.	Nu geven we aan waar de image naartoe wordt geschreven.

![FTK Imager image maken](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Create_Image.png)

6.	Laat de selectie staan zoals hierboven weergegeven en klik op de knop "Add", iets links van het midden van het scherm.
7.	Selecteer de optie E01, omdat dit het meest gangbare formaat voor digitale forensics is en een gecomprimeerde image mogelijk maakt.

![FTK Imager imagetype](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Image_Type.png)

8.	Klik op Next en vul de zaakinformatie in (deze wordt aan het imagebestand toegevoegd)

![FTK Imager bewijsinformatie](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Evidence_Information.png)

- Vul de velden in:
  -	Case Number: het zaaknummer van Wildcard Group
  -	Evidence Number: eventueel uw eigen referentienummer, of leeg laten
  -	Unique Description: vermeld de HOSTNAAM van de computer
  -	Examiner: uw naam of initialen
  -	Notes: alle aanvullende informatie die u aan Wildcard Group wilt meegeven, bijv. **OS-volume – geïnfecteerde domain controller DC1** of **Herstelde image SCCM-server fysieke schijf 2**


9.	Klik op Next
10.	Geef de locatie voor de image en de bestandsnaam op (zonder extensie).

![FTK Imager doellocatie image](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Image_Destination.png)

11.	Om te voorkomen dat de schijfimage in talloze kleine losse bestanden wordt opgesplitst, vult u een groot getal in bij Image Fragment Size (bijv. 50.000) of zet u deze op 0 om segmentatie helemaal te voorkomen.
12.	Zet de compressie op 9 om de kleinst mogelijke image te maken (dit versnelt de dataoverdracht en de upload)

![FTK Imager instellingen doellocatie](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Image_Destination_Tweaks.png)

13.	Klik op Finish
14.	Klik op Start

![FTK Imager start image maken](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Create_Image_Start.png)

15.	Wacht tot het proces is voltooid.
16.	Na afloop worden de images geverifieerd om te controleren of de oorspronkelijke bron en de image identiek zijn. Bij tijdsdruk kan deze stap worden overgeslagen door de verificatie af te breken of het vakje "Verify images after they are created" niet aan te vinken.
17.	Verzamel uw imagebestanden in de opgegeven map.
