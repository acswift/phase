
<!-- vim: set foldmethod=marker fmr=###,--- :-->

*[English version](README.md)*

# Fichiers sources

Les dossiers de cette section correspondent aux étapes de création d’une color map :
1. dossier `psd` : créez un fichier `.psd` de 1200x300 px contenant une double image d’exemple et le calque de réglage souhaité  
   - Fichier › Informations sur le fichier… dans Photoshop pour nommer la color map  
   - nom anglais de la color map dans `Titre du document`  
   - nom français de la color map dans `Auteur`
2. dossier `cube` : exportez la table de correspondance en fichier `.cube`
3. dossier `png-prelim` : ajoutez un masque de fusion qui désactive le calque de réglage sur l’une des images d’exemple, puis « Enregistrer sous… » en PNG
4. dossier `color-maps` (page principale) : placez le fichier `.cube` dans le PNG avec `embed-lut.py`, lancé depuis la racine du dépôt :

```
python3 -I embed-lut.py source-files/png-prelim/alien-prelim.png source-files/cube/alien.cube color-maps/alien.png
```

L’outil copie le PNG tel quel et y ajoute le fichier `.cube`, compressé, dans un bloc supplémentaire que Phase lit quand l’image est collée. Réenregistrer le résultat dans Photoshop supprime ce bloc : modifiez plutôt le PSD et relancez l’outil.

-----
### Origine des fichiers LUT

Origine des LUT proposées sur notre page principale.

##### Créations Phase

- Alien
- Aqua
- Black & White
- Heat Map (inspirée de Photo Booth)
- Monochrome
- Spectrum
- Yellow

-----
##### Adobe Photoshop

Celles-ci sont fournies par défaut dans le panneau **Correspondance de couleurs** de Photoshop :

- `3Strip`, devenue 3 Strip
- `filmstock_50`, devenue Bright Life
- `Fuji ETERNA 250D Fuji 3510 (by Adobe)`, devenue FE2F3
- `Fuji REALA 500D Kodak 2393 (by Adobe)`, devenue Lush Life
- `TealOrangePlusContrast`, devenue Orange Teal

Il y en a beaucoup d’autres.

-----
##### PresetPro

PresetPro propose plus de 150 fichiers `.cube` gratuits — le site vaut vraiment le détour !

- [Color 400](https://www.freepresets.com/product/free-lightroom-preset-color-400/)
- [Lomographic](https://www.freepresets.com/product/free-lut-lomography/)
- [Moody Film](https://www.freepresets.com/product/free-lut-moody-film-lookup-table/)
- [Moody Stock](https://www.freepresets.com/product/free-lut-moody-stock/)
- [Portra 400](https://www.freepresets.com/product/free-lut-portra-400-lookup-table/)
- [Sea Breeze](https://www.freepresets.com/product/free-lut-sea-breeze/)

-----
##### Stock Presets

Stock Presets propose environ 25 fichiers `.cube` gratuits.

- [Roadrunner](https://www.stockpresets.com/product/free-lightroom-preset-profile-roadrunner/)

