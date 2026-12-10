# Activitat còpies de seguretat

## Presentació de l'activitat

### Introducció al cas

Anem a veure un exemple pràctic de còpies de seguretat, en aquest cas, sobre equips Windows 11 usant l’eina Duplicati. L’objectiu és documentar el procés d’instal·lació, configuració i execució de les còpies de seguretat.

### Durada de l'activitat

La durada estimada de l'activitat és de 3 hores.

### Objectius de l'activitat

L’objectiu d’aquesta activitat és realitzar i documentar una política de còpies de seguretat tant pels equips client Windows.

### Competències treballades

a) Determinar la logística associada a les operacions d’instal·lació, configuració i manteniment de sistemes microinformàtics, interpretant-ne la documentació tècnica associada i organitzant els recursos necessaris.
c) Instal·lar i configurar programari bàsic i d’aplicació, assegurant-ne el funcionament en condicions de qualitat i seguretat.
j) Elaborar documentació tècnica i administrativa del sistema, complint les normes i reglamentació del sector, per al seu manteniment i l’assistència al client.

### Resultats d'aprenentatge i criteris d'avaluació

RA2. Gestiona dispositius d'emmagatzematge descrivint els procediments efectuats i aplicant tècniques per assegurar la integritat de la informació.

2.5 Selecciona estratègies per a la realització de còpies de seguretat.
2.6 Té en compte la freqüència i l'esquema de rotació.
2.7 Realitza còpies de seguretat amb diferents estratègies.

### Continguts

2.4 Còpies de seguretat i imatges de suport. Mitjans d'emmagatzematge.

### Capacitats clau

- Autonomia
- Organització del treball
- Responsabilitat
- Resolució de problemes

### Semàfor ús de la IA

🟠 Aquesta activitat permet un ús parcial o restringit.

- Permès per com a eina de suport en la millora de la redacció dels informes, cerca preliminar d'informació, estructuració d'idees o explicació de conceptes teòrics complexos.
- Condicions: Cal processar, entendre i validar sempre els resultats rebuts. **Està totalment prohibit copiar l'enunciat d'un exercici directament al xat de la IA i enganxar la resposta generada** per al lliurament final sense treball propi ni anàlisi crítica.

## Realització pràctica

Tot i que en entorns empresarials no és habitual fer còpia dels arxius locals dels equips clients, perquè habitualment es treballa amb servidors de fitxers, en aquest cas se’ns demana fer una excepció amb un equip Windows 11. En aquest equip es guarda informació important que no es vol tenir accessible al servidor de fitxers de l’empresa. Per aquest motiu és necessari definir una política de còpies de seguretat seguint l’esquema 3-2-1, es farà una còpia de seguretat a un disc secundari que té el propi equip i una segona còpia al cloud, en aquest cas, Google Drive usant l’eina **Duplicati**.

Com a prova de concepte per crear la guia, creareu una màquina virtual Windows 11 amb dos discos, en un instal·leu el sistema operatiu i un de secundari de 10 GB que servirà per emmagatzemar les còpies de seguretat. Per simular la part de Google Drive, **useu un compte que no sigui el d’escola** (podeu crear un compte específic per l’activitat).

Es desitja fer còpies de seguretat del perfil de l’usuari cada hora al disc secundari i a les 18:00 a Google Drive.

Documenteu el procediment de instal·lació de Duplicati, la configuració dels plans de còpies i observeu el funcionament. Per això, afegiu arxius a les carpetes de l’usuari, especialment a Documents. Podeu usar com a referència i ajuda el document [Guia còpies de seguretat amb Duplicati](Duplicati.md).

## Materials i enllaços de suport

- [Duplicati](https://www.duplicati.com/)

- J. Ripoll, "Còpies de seguretat amb Duplicati", Maig del 2021. disponible a: [https://javierripoll.es/2021/05/02/copias-de-seguridad-decentes-en-tu-casa/](https://javierripoll.es/2021/05/02/copias-de-seguridad-decentes-en-tu-casa/)

- [WaytoIT. Creando archivos de prueba con fsutil](https://waytoit.wordpress.com/2015/03/15/creando-archivos-con-fsutil/)

> [!NOTE]
> Información útil que los usuarios deben conocer, incluso al leer por encima.
