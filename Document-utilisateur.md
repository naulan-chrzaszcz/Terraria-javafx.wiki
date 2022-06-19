# **Document utilisateur**
## Description du jeu
### Son objectif
L'objectif de ce jeu est de survivre un an sans se faire tué par les slimes.
![Sans-titre](https://user-images.githubusercontent.com/67024770/174435188-c6efc181-bbe7-4a06-a7aa-8e51ee312cb3.gif)

### Les actions possible dans le jeux.
#### Avec la souris
- Clic gauche: Attaquer / Casser des blocs.
- Clic droit: Interagir avec l'objet dans la main ou l'objet présent à l'écran.
- Molette haut: Change de case de l'inventaire vers la gauche.
- Molette bas: Change de case de l'inventaire vers la droite.
#### Avec le clavier
- La touche `Z`: Permet de faire l'action `saut` au joueur.
- La touche `Espace`: Permet de faire l'action `saut` au joueur.
- La touche `Q`: Permet de faire l'action `mouvement vers la gauche` au joueur.
- La touche `D`: Permet de faire l'action `mouvement vers la droite` au joueur.
- La touche `M`: Permet de faire apparaitre le menu de construction.
- Les touches `1` jusqu'à `9`: Permettent de se placer précisément sur une case de l'inventaire.

*Les touches de tests*
- La combinaison des touches `CTRL` + `MAJ` + `N`: Permet de mettre la nuit dans le jeu.
- La combinaison des touches `CTRL` + `MAJ` + `J`: Permet de mettre le jour dans le jeu.
- La combinaison des touches `CTRL` + `MAJ` + `P`: Permet de faire apparaitre un [`slime`]() sur le terrain

# ![player_idle](https://user-images.githubusercontent.com/67024770/174480184-d2fb6c64-0eaf-4fba-a814-31a46d8dd35c.png) Le joueur
### Les points de vie
Le joueur possède au lancement du jeu, 4❤.
### L'inventaire
Le joueur possède un inventaire contenant 9 cases de rangement, chaque case peut accumuler 16 blocs.
### Le saut
Une fois que la touche pour faire l'action du `saut` est enclenchée, le joueur pourra sauter de 2 blocs de hauteurs environs et de 4 blocs en largeur environ

# ![clock](https://user-images.githubusercontent.com/67024770/174480211-98a58301-1a11-43b3-b208-df6facb0b29e.png) Cycle jour/nuit
![cyclejournuitterrarialike](https://user-images.githubusercontent.com/67024770/174475219-b7858f18-55f5-431f-8de8-2f6675dcccc8.gif)
### Le jour
- Les [`lapins`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#le-lapin) apparaissent.
- Les [`hautes herbes`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#-le-bloc-dhaute-herbe) apparaissent.
### La nuit
- Les [`slimes`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#le-slime) apparaissent.

# Les jours qui passent
- Les `arbres` apparaissent une fois un jour passé.

# Les blocs
## ![dirt-top](https://user-images.githubusercontent.com/67024770/174469900-55a1fa1d-a7d6-4b51-9e89-8d2ab1e24b68.png) ![floor-left](https://user-images.githubusercontent.com/67024770/174469909-8b964303-bb0b-4400-8fb9-a0e1d9a43bae.png) ![floor-right](https://user-images.githubusercontent.com/67024770/174469914-b1b5d6e5-7ef5-412b-8993-aa40dcacd179.png) ![floor-top](https://user-images.githubusercontent.com/67024770/174469919-a94e7a8d-19c8-4bc2-b2b0-cd34982bcaf3.png) Le bloc de `terre`
### Détails
Le bloc de `terre`, pouvant être cassé et placé, permet au joueur de faire des murs de `terre`, faire des tours de `terre` afin de monter voir les autres îles flottantes.

### Durabilité
Qu'importe votre outil en main, le bloc de `terre` sera cassé au bout de 3 clics 


## ![rock-fill](https://user-images.githubusercontent.com/67024770/174470863-3fa736ae-bbae-4393-9160-fd62d699187c.png) Le bloc de `roche`
### Détails
Le bloc de `roche`, pouvant être fabriqué et placé, est cassable uniquement avec une [`pioche`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#la-pioche) , il permet au joueur de faire des [`crafts`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-crafts) grâce aux drops du bloc, mais comme la [`terre`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#le-bloc-de-terre), il permet de faire des murs et de faire des tours de `pierre` pour visiter les autres îles flottantes.

### Durabilité
Si l'objet dans la main du joueur n'est pas une pioche, la durabilité sera infinie car on lui inflige aucun dégâts, sinon une fois la pioche en main, le bloc sera cassé au bout de 5 clics

### Drops
Une fois le bloc cassé, la roche donnera:
- 3 de [`pierres`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)
- 1 chance sur 2 d'avoir du [`charbon`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)
- 1 chance sur 20 d'avoir un [`lingot de fer`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)


## ![tree-sheet](https://user-images.githubusercontent.com/67024770/174471690-340c92f4-75a8-4db5-ad7a-43e9e957520d.png) Le bloc de `tronc d'arbre`
### Détails
Le bloc de `tronc d'arbre`, pouvant être cassé, permet au joueur de faire des [`crafts`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-crafts) grâce au drop du bloc.

### Durabilité
Qu'importe votre outils en main, le bloc de `tronc d'arbre` sera cassé au bout de 4 clics

### Drops
Une fois le bloc cassé, il donnera 1 ![wood](https://user-images.githubusercontent.com/67024770/174482801-69f209f2-d5dc-4ae3-b2c1-82e3c50e395a.png) [`tronc de bois`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items) et 3 ![stick](https://user-images.githubusercontent.com/67024770/174482783-b0d548e1-0c7b-4c2f-bab4-554dd6d1664b.png) [`bâtons`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)


## ![torch](https://user-images.githubusercontent.com/67024770/174472267-6fca615b-527b-4d95-9e24-c958d34a3747.png) Le bloc de `torche`
![torcchexemple](https://user-images.githubusercontent.com/67024770/174478016-c2010578-5cbc-4fbe-89ec-e3ae59864c27.gif)
### Détails
La `torche`, pouvant être fabriquée, cassée et placée, permet au joueur d'éclairer les environs dans des endroits sombre comme les mines ou bien quand il fait nuit.

### Durabilité
Qu'importe votre outil en main, la `torche` sera cassé au bout d'un clic


## ![tall-grass](https://user-images.githubusercontent.com/67024770/174472422-1353437c-ce9d-468f-b383-f6e1d22d4c80.png) Le bloc d'`haute herbe`
![tallgrassgrowth](https://user-images.githubusercontent.com/67024770/174477891-bb96fef8-cf51-4019-91fa-715119f28ab3.gif)
### Détails
Le bloc d'`haute herbe`, pouvant se reproduire et être cassée, permet au joueur de faire des [`crafts`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-crafts) grâce aux drops du bloc. Lors de leurs apparition elle produit une animation de pousse.

### Durabilité
Qu'importe l'outil en main, Le bloc d'`haute herbe` sera cassé au bout de 2 clics.

### Reproductivité
Les `hautes herbes` se reproduisent selon le tick du jeu et uniquement lorsqu'il fait jour, si une `haute herbe` apparait sur le terrain, elle va se reproduire en faisant apparaître deux autres `hautes herbes`, une à sa droite et l'autre à sa gauche.

### Drops
Une fois le bloc cassé, l'`haute herbe` donnera 1 à 3 ![fiber](https://user-images.githubusercontent.com/67024770/174482506-c41d0e11-8779-46a6-992d-f38cdf9cbb23.png) [`fibre`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)(s). 

# Les outils
## ![pickaxe](https://user-images.githubusercontent.com/67024770/174476583-8ca6dc55-32ff-4d03-bda3-95cac7917d73.png) La pioche
### Détails
La pioche permet de casser principalement la ![rock-fill](https://user-images.githubusercontent.com/67024770/174482523-f4f59e49-24d5-461e-8a07-c3400ddc289f.png) [`roche`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#-le-bloc-de-roche).

### Durabilité
Par défaut, la pioche aura la possibilité de casser 100blocs avant de se casser, mais cette valeur est multipliée par un coefficient dépendant du matériau utilisé pour sa construction
- Une pioche en bois aura comme coefficient multiplicateur: 1.0
- Une pioche en pierre aura comme coefficient multiplicateur: 1.5
- Une pioche en fer aura comme coefficient multiplicateur: 2.0

## ![sword](https://user-images.githubusercontent.com/67024770/174476587-cab08540-4202-47a1-a7e1-fa763de97ac8.png) L'épée
### Détails
L'épée permet d'augmenter les dégâts contre les animaux et  les ennemis.

### Durabilité
Par défaut, l'épée aura la possibilité de casser 100blocs avant de se casser, mais cette valeur est multipliée par un coefficient dépendant du matériau utilisé pour sa construction
- Une épée en bois aura comme coefficient multiplicateur: 1.0
- Une épée en pierre aura comme coefficient multiplicateur: 1.5
- Une épée en fer aura comme coefficient multiplicateur: 2.0

### Dégâts
Par défaut, l'épée inflige 2❤ de dégâts, mais cette valeur est multipliée par un coefficient dépendant du matériau utilisé pour sa construction
- Une épée en bois aura comme coefficient multiplicateur: 1.0
- Une épée en pierre aura comme coefficient multiplicateur: 1.5
- Une épée en fer aura comme coefficient multiplicateur: 2.0

# Les entités
## Le lapin
![lapin-terraria](https://user-images.githubusercontent.com/67024770/174477079-83b3ba17-33c8-4cdb-96a8-072a543c8783.gif)
### Détails
Les lapins apparaissent uniquement le [`jour`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#le-jour)

### Les points de vie
Les lapins ont 3❤.

### Comportement
Ils vont sauter sur le terrain de manière aléatoire et sont assez intelligents pour ne pas tomber dans le vide, s'il détecte 2 blocs de vide sous ses pieds, il ne vas pas tenter d'y aller et va faire machine arrière en changeant sa direction. 


## Le slime
![slimeattack-terraria](https://user-images.githubusercontent.com/67024770/174477728-13e47c94-f638-4b40-b56c-bf1ca74a4c57.gif)
### Détails
Les slimes apparaissent uniquement la [`nuit`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#la-nuit)

### Les points de vie
Les slimes possèdent 3❤.

### Dégâts
Ils infligent 1❤ au joueur.

### Comportement 
Ils vont sauter une leurs animation de petit rebond terminée. Ils sont attirés par le joueur ils vont toujours se diriger vers le joueur.


# Les items
_(Je vais juste lister brutalement les items qu'on peut avoir dans le jeu et ceux qui sont mangeable auront leurs point dédié)_
- ![coal](https://user-images.githubusercontent.com/67024770/174481439-6e1ec202-424e-4052-a374-fe2d7124ca5f.png) `Charbon`
- ![fiber](https://user-images.githubusercontent.com/67024770/174481440-e8807ea1-3820-48df-8ff0-b4049fb545cd.png) `Fibre`
- ![iron](https://user-images.githubusercontent.com/67024770/174481443-cf4b5e8f-676c-4119-9897-6a28e39f2bf5.png) `Lingot de fer`
- ![meat](https://user-images.githubusercontent.com/67024770/174481445-72903251-4f98-4653-bb52-87ac10575227.png) [`Viande`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#la-viande)
- ![pierre](https://user-images.githubusercontent.com/67024770/174481448-ecd0b63f-d6e0-4a89-9326-c6f4fcf35691.png) `Pierre`
- ![stick](https://user-images.githubusercontent.com/67024770/174481460-ace9d333-f61e-4a82-9c42-ccc8f1129eb7.png) `Bâton`
- ![vodka](https://user-images.githubusercontent.com/67024770/174481462-53f19146-a64b-4e94-98f0-bb6a75463ebc.png) [`Vodka`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#vodka)
- ![wood](https://user-images.githubusercontent.com/67024770/174481466-5baa053d-f7fa-4a98-aa2e-fc065899bb56.png) `Buche` (Ou tronc d'arbre)
## ![meat](https://user-images.githubusercontent.com/67024770/174482115-3fad1afd-805e-4046-9f9d-5f950c4f7660.png) La viande
### Effet
La viande, une fois mangée fera regagner au joueur un point de vie donc 1❤ s'il en avait perdu.

## ![vodka](https://user-images.githubusercontent.com/67024770/174482100-5e666d04-a1b2-4413-9fb8-9d40cf158b5c.png) Vodka
![vodka-effect](https://user-images.githubusercontent.com/67024770/174481848-6a5b1dbd-e161-4e96-b34f-38cab25b1b33.gif)
### Effet
Une fois la vodka but, l'écran sera perturbé pendant 10s 

# Les crafts
## ![rock-fill](https://user-images.githubusercontent.com/67024770/174482390-1060b55a-ed25-4cbf-a0c5-70c0f7d455ab.png) La [`Roche`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#-le-bloc-de-roche)
Pour construire une roche, il faudra avoir 4 ![pierre](https://user-images.githubusercontent.com/67024770/174482226-95261063-05c9-4e58-bbb7-c0d7fe699436.png) [`Pierres`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)
## ![torch](https://user-images.githubusercontent.com/67024770/174482580-974e34a4-91b1-4177-aa8f-8fc64c85b6b0.png) La [`Torche`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#-le-bloc-de-torche)
Pour construire une torche, il faudra avoir 1 ![coal](https://user-images.githubusercontent.com/67024770/174482277-6357029c-07b7-4ce2-99b8-f3883b5e1f20.png) [`Charbon`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items) et 1 ![wood](https://user-images.githubusercontent.com/67024770/174482309-fb8cfb59-8344-42fc-ba09-a65855af5269.png) [`Bâton`](https://github.com/NaulaN/SAE-Terraria-Like/wiki/Document-utilisateur#les-items)
## ![pickaxe](https://user-images.githubusercontent.com/67024770/174482929-8f05f3b4-887b-469d-9a0d-72711bd9ca68.png) La `Pioche`
Pour construire une pioche, il aura plusieurs possibilité:
- La construire en bois ![wood](https://user-images.githubusercontent.com/67024770/174482988-422151c4-6ff5-4f06-adcf-a7cb53c1b0a9.png)
- La construire en pierre ![pierre](https://user-images.githubusercontent.com/67024770/174482994-40d1663f-4ec3-45f0-aa55-2355e406dff3.png)
- La construire en fer ![iron](https://user-images.githubusercontent.com/67024770/174482996-b3d9fd3d-3582-4524-9933-cd73c2e5c6f9.png)

Ensuite, après avoir choisi le matériau, il vous faudra 2 ![stick](https://user-images.githubusercontent.com/67024770/174482985-8f72bfbe-5f8a-4284-93f3-e4a6bf8f8b4b.png) [`bâtons`]() et 3 du matériau choisi (Rappel: ![wood](https://user-images.githubusercontent.com/67024770/174483035-d1679187-179d-4b5d-b42a-2abd7a0d0023.png), ![pierre](https://user-images.githubusercontent.com/67024770/174483041-2ea049bf-8132-430e-bdd8-f62db93697b4.png), ![iron](https://user-images.githubusercontent.com/67024770/174483046-3ced0c8a-0ffe-459b-a1ba-93a8affb754f.png)).




