## De verzamelde bestanden comprimeren en uploaden
Omdat dd-images ongecomprimeerde kopieën zijn en grote delen lege schijfruimte bevatten, laten ze zich over het algemeen goed comprimeren. Door de omvang te verkleinen gaat er geen tijd verloren tijdens het uploaden.
```shell
cd /mnt/external/
zip disk_images.zip *.dd
```
Met tar/gzip zijn de commando's als volgt:
```shell
cd /mnt/external/
tar -czf disk_images.tar.gz *.dd
```
Door dit te doen telkens nadat u een schijfimage hebt gemaakt, bespaart u ruimte op uw externe medium. De commando's zijn echter bedoeld om uit te voeren nadat u de eerste schijfimages hebt gemaakt.

### Uploaden
Raadpleeg de onderstaande pagina's voor instructies over het uploaden
* [Uploadinstructies](Upload-NL)
