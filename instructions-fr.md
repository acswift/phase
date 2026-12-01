
<!-- vim: set foldmethod=marker fmr=###,--- :-->

*[English version](instructions.md)*

# Créez vos propres effets

Une color map de Phase remplace la couleur de chaque pixel par une nouvelle valeur prise dans une **table de correspondance** (en anglais [look-up table](https://aftershoot.com/blog/lut/), ou LUT).

Phase utilise les fichiers `.cube`, le format de LUT le plus courant.

---

### Créez votre effet dans Photoshop

1. téléchargez [color-map.psd](color-map.psd)

<p align="center">
<img src="images/color-map.png" alt="color-map.psd" height="300">
</p>

2. remplacez l’image d’exemple (facultatif)  
   *pour des raisons de licence, un défaut visuel a été ajouté*
3. utilisez un calque de réglage pour créer votre effet  
   - Balance des couleurs, Correction sélective, Correspondance de couleurs, Courbe de transfert de dégradé, Courbes, Exposition, Filtre photo, Isohélie, Mélangeur de couches, Négatif, Niveaux, Noir et blanc, Seuil, Teinte/Saturation ou Vibrance  
   - choisissez le mode de fusion souhaité
4. masquez ou supprimez les calques de réglage inutilisés
5. menu **Fichier › Exporter › Tables de correspondance des couleurs…**
   - points de grille : `64 / élevée`  
   - formats : `CUBE`

**Collez le fichier `.cube` dans les réglages de Phase.**

<details><summary>Détails supplémentaires</summary><br>

Phase utilise l’espace colorimétrique `Display P3`. Dans Photoshop :
- Édition › Convertir en profil… › `Display P3`

Pour exporter un fichier `.cube`, le fichier Photoshop doit contenir *seulement* deux calques visibles :
- un calque d’arrière-plan
- un calque de réglage

Pour convertir un calque normal en arrière-plan :
- Calque › Nouveau › Arrière-plan d’après un calque

</details>

---
### Coller un fichier `.cube` dans les réglages de Phase

Pour transférer le fichier `.cube` de votre ordinateur vers votre téléphone :
- envoyez-vous le fichier par message
- envoyez-vous le fichier par e-mail
- enregistrez le fichier dans iCloud, puis copiez-le depuis l’app Fichiers de l’iPhone

Une fois le fichier sur votre iPhone :
1. appuyez longuement sur le fichier et choisissez « Copier »
2. dans les réglages de Phase, appuyez longuement sur une color map ou un emplacement vide et choisissez « Autoriser le collage »
3. touchez la nouvelle color map pour la renommer

---
### Créer une color map en PNG (facultatif)

*macOS uniquement — pour les habitués du Terminal*

Les color maps de ce site sont accompagnées d’une image d’aperçu :

![Aperçu de la color map Yellow](color-maps/yellow.png)

Pour donner une image d’aperçu à *votre* color map, utilisez le script Python fourni, `embed-lut.py`.

Téléchargez les fichiers suivants *(cherchez le bouton ↓, en haut à droite intitulé « Download raw file »)* :
- [aqua.psd](source-files/psd/aqua.psd)
- [embed-lut.py](embed-lut.py)

Ouvrez `aqua.psd` dans Photoshop et :
1. menu **Fichier › Informations sur le fichier…**  
   - `Titre du document` : le nom anglais de la color map (16 caractères max.)
   - `Auteur` : le nom français de la color map (facultatif)
2. dans le panneau Propriétés, remplacez la LUT `aqua` par votre propre fichier `.cube`
3. menu Fichier › Enregistrer sous…, format PNG, en cochant **Inclure le profil colorimétrique**  
   (utiliser « Exporter » supprime le nom de la color map)

Vous aurez besoin du PNG enregistré à l’étape suivante.

Pour intégrer le fichier `.cube` dans le PNG, ouvrez le Terminal et :
1. tapez `python3 -I ` (avec une espace à la fin)
2. faites glisser dans la fenêtre du Terminal, dans cet ordre :
   - `embed-lut.py`
   - le `PNG` enregistré plus haut
   - le fichier `.cube` exporté
3. appuyez sur la touche retour dans le Terminal

La color map finale apparaîtra à côté du PNG d’origine, avec `.lut` ajouté à son nom.

*Remarque : modifier le PNG final dans Photoshop supprime les informations de la color map*

---
### Autres fichiers `.cube`

De nombreux sites proposent des fichiers LUT gratuits :
- [freepresets.com](https://www.freepresets.com/product-category/free-luts-color-lookup-table/)
- [giggster.com](https://giggster.com/guide/free-luts/)

La plupart des fichiers `.cube` fonctionnent avec Phase — voir plus haut pour les copier dans les réglages de Phase.

---

*[Retour à la page principale](README-FR.md)*
