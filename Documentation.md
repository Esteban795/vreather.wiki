Bienvenue dans le wiki de vreather, une application VR qui simule la météo de Saguenay en temps réel ! 


### Comment télécharger le projet ?

Clonez le projet 
```
git clone https://github.com/Esteban795/vreather.git
```

### Ajouter dans Unity 

Ouvrez Unity Hub, et dans "Projects", cliquez sur l'option "Add" et choisissez "Add project from disk".

Choisissez le dossier cloné précédemment.

### Comment lancer le projet ?

Si vous avez déjà une clé API OpenWeather, créez le fichier /Assets/StreamingAssets/config.json et glissez-la dedans. Sinon, demandez-nous le fichier.

Cliquez simplement sur la flèche de lancement du projet, comme n'importe quel autre projet Unity.

### Liste des features
- Déplacement continu
- Téléportation 
- Rotation angulaire
- Saut
- Utilisation de l'API OpenWeather pour afficher les informations liées à la météo
- Influence des informations météos sur l'environnement en direct : nuages, pluie, neige, vents et soleil.
- Boutons avec retour visuel et audio spatialisé qui permettent d'actualiser la météo, ou de changer d'environnement
- Lumière naturelle et artificielle

### Qu'est ce que je peux faire dans le monde ?

Une fois dans le monde, vous pouvez vous téléporter en maintenant le joystick droit vers l'avant puis en le relâchant à l'endroit voulu.
Vous pouvez également vous déplacer en continu à l'aide du joystick gauche. Pour regarder autour par incréments de 90°, inclinez le joystick droit vers la droite ou la gauche.

### Et les boutons ?

Vous verrez sur les murs 2 boutons. Pour les utiliser, il faut utiliser les gâchettes latérales des manettes.
Le bouton de gauche affiche l'UI avec les informations sur la météo récupérés via l'API OpenWeather.
Le bouton de droite permet d'alterner entre trois environnements disponibles : un `camping`, une `ville` et un `paysage d'automne`

### Comment est gérée la simulation météo ?

La simulation météo se base sur l'asset WeatherMaker et son système de profils. En effet, l'idée est de récupérer les données d'OpenWeather, notamment l'ID de la météo actuelle (voir [leur doc](https://openweathermap.org/weather-conditions#Weather-Condition-Codes-2)), et en fonction de celui-ci de dire à WeatherMaker d'appliquer le bon profil météo (pluie, vent, soleil...).
On récupère également l'heure actuelle, avec la skybox également gérée par WeatherMaker, et la direction/vitesse du vent.
Les données sur le vent sont ensuite transmises à un shader pour faire bouger les arbres en fonction du vent, avec plus ou moins d'intensité et dans la direction de celui-ci.

### L'UI sur la fenêtre affiche "New Text" partout, que faire ?

Vérifiez que vous avez bien glissé la bonne clé API au bon endroit (voir [comment lancer le projet](https://github.com/Esteban795/vreather/wiki/Documentation/#comment-lancer-le-projet-)).
