# Stiftplotter FR – traceur et découpe SVG pour imprimante 3D

Version française de [Stiftplotter](https://github.com/addicted2create/Stiftplotter) d'**addicted2create**, adaptée par Plarkass.

Outil gratuit qui tourne dans le navigateur et convertit un fichier SVG en G-code. Avec un porte-stylo, l'imprimante 3D devient un traceur. Avec une lame traînante, elle découpe du vinyle. Au démarrage, on choisit le mode : **Dessin** ou **Découpe**.

Tout se passe localement dans ton navigateur : aucun fichier n'est envoyé, aucune donnée ne sort. Les derniers réglages sont mémorisés uniquement dans ton navigateur.

> **IMPORTANT : lis d'abord les sections « Consignes de sécurité » et « Avertissement ». L'utilisation se fait entièrement à tes risques.**

## Nouveautés de la version FR

- **Interface entièrement en français** : libellés, aides « ? », guides, dialogues, messages du chargeur SVG et commentaires du G-code (en ASCII, sans accents, pour ne gêner aucun firmware).
- **Profils machine** : Bambu Lab X2D, Bambu Lab A1 mini, Creality Ender 5 (Marlin ou Klipper), Dagoma DiscoEasy 200, plus « Autre Marlin » et « Autre Klipper ». Un profil règle la taille du plateau et plafonne la vitesse Z. Il ajoute aussi les commandes propres au firmware :
  - **Marlin** : la Partie 1 envoie `M84 S0`, sinon Marlin coupe les moteurs après environ 2 minutes d'inactivité et la position prise au homing est perdue avant la Partie 2. La Partie 2 remet ensuite `M84 S120`.
  - **Klipper** : même principe avec `SET_IDLE_TIMEOUT TIMEOUT=7200`, puis retour à 600 s.
  - **Bambu** : G-code identique à l'original.
- **Bouton « Centrer la feuille sur le plateau »**, et recentrage automatique au changement de machine ou si un nouveau format de feuille déborde. Nouveau format carré 150 × 150 (adapté à l'A1 mini).
- **G-code environ 20 % plus léger** : l'avance F n'est réécrite que lorsqu'elle change, les zéros inutiles sont supprimés et les mouvements nuls ignorés. Le tracé reste identique au micromètre près.
- **Aperçu plus fluide** sur les gros motifs : tracé mis en cache (`Path2D`) et un seul rendu par image pendant le glisser-déposer.
- **Reprise des réglages** de la version allemande s'ils existent sur la même adresse (clé `stiftplotter-x2d-settings-v1`). Les nouveaux réglages sont stockés sous `stiftplotter-fr-settings-v1`.
- **Déploiement conteneur** (nginx sans privilèges, en lecture seule) prêt pour Dockhand et Nginx Proxy Manager.
- **Moteur chargé sans `eval`** si la CSP l'interdit (repli par script inline) : la CSP nginx n'a donc pas besoin de `'unsafe-eval'`.
- **Hébergement en artifact Claude** : là, la page ne peut pas télécharger de `.gcode` elle-même, donc les fichiers sont livrés dans un `.zip` (une seule confirmation). Partout ailleurs, téléchargement direct des `.gcode`.

Dimensions des profils (valeurs de départ, **à vérifier sur ta machine**) : X2D 256 × 256, A1 mini 180 × 180, Ender 5 220 × 220, DiscoEasy 200 × 200.

---

## Déroulé en 6 étapes

### 1. Installer le stylo et trouver la hauteur Z
- Fixer le porte-stylo sur la tête et placer le stylo de sorte que sa pointe dépasse de quelques millimètres sous la buse (idéalement guidée par un ressort).
- Fixer la feuille à plat sur le plateau, sans qu'elle puisse glisser (ruban de masquage ou aimants).
- Descendre la tête prudemment **par le haut**, par petits pas, jusqu'à ce que la pointe touche juste le papier.
- **Noter cette valeur Z** (« Z stylo bas », le stylo touche le papier). « Z stylo haut » = cette valeur + 3 à 5 mm.
- Ne jamais descendre brusquement ou trop bas : stylo, support, buse et plateau peuvent être endommagés.

### 2. Retirer le porte-stylo
Le homing ne doit **pas** se faire avec le porte-stylo monté : la tête vient alors palper le plateau.

### 3. Générer le G-code
1. Ouvrir la page, choisir la **machine** et charger un fichier SVG (ou le glisser dans la fenêtre).
2. Saisir la taille de la feuille et la position de son coin inférieur gauche (ou « Centrer la feuille sur le plateau »).
3. Choisir taille, rotation, décalage et style de tracé. Vérifier le résultat dans l'aperçu et avec la simulation.
4. Reporter les valeurs notées dans **Z stylo haut** et **Z stylo bas** (cadre jaune).
5. Cliquer sur « Enregistrer le G-code … » et confirmer les deux hauteurs Z. Deux fichiers sont créés :
   - `…_Partie1_Homing.gcode`
   - `…_Partie2_Dessin.gcode`
6. Transférer les deux fichiers sur l'imprimante (clé USB, réseau, Bambu Studio, Mainsail/Fluidd…). Selon la machine, un fichier `.gcode` brut peut être refusé (Bambu : passer par un `.gcode.3mf`).

### 4. Lancer la Partie 1 (homing, **sans** porte-stylo)
L'imprimante prend son origine, puis Z remonte de 50 mm. Attendre la fin.

### 5. Monter le porte-stylo
Monter le porte-stylo avec le stylo, **sans** déplacer la tête à la main. Vérifier la feuille, puis le serrage du stylo et du support.

### 6. Lancer la Partie 2 (dessin, **avec** porte-stylo)
Lancer la Partie 2 et **rester à côté de l'imprimante**, le doigt sur le bouton d'arrêt. La première fois, tester un dessin petit et simple. Si le stylo n'écrit pas, diminuer « Z stylo bas » par pas de 0,2 mm. S'il appuie ou gratte, l'augmenter.

---

## Mode « Découpe » (lame traînante)

En mode découpe, seuls les **contours** du SVG sont coupés (trous compris, pas de remplissage). Les contours intérieurs passent d'abord, le contour extérieur en dernier. L'outil compense le déport de la lame (arcs aux angles, surcoupe sur les formes fermées). Usage typique : autocollants en vinyle sur papier support (« kiss-cut » : le film est coupé, pas le support).

Même déroulé que pour le dessin, avec ces différences :
1. Insérer la lame dans le porte-lame (elle doit à peine dépasser) et fixer le support sur la tête. Ne **pas** le laisser monté pour le homing.
2. Poser le matériau à plat et immobilisé sur un **tapis de découpe ou une plaque martyre**. Le plateau doit être protégé.
3. Trouver « Z lame basse » par le haut, par petits pas, et la vérifier avec une **découpe d'essai** sur une chute : film traversé, support intact.
4. Ajuster si besoin le déport de lame, l'angle d'angle et la surcoupe (explications via le « ? »).
5. Convertir texte et formes en chemins dans Inkscape. Les polices monotrait (Hershey) ne conviennent pas à la découpe.
6. Enregistrer le G-code, lancer la Partie 1 (homing) sans porte-lame, monter le porte-lame, puis lancer la Partie 2 (découpe).

Le porte-lame est rigide et ne compense aucune différence de hauteur : ne couper que du matériau fin et bien à plat (film, papier).

---

## Consignes de sécurité et avertissements

- **Ne jamais laisser tourner sans surveillance.** Rester présent, surtout au premier passage avec une nouvelle configuration, et pouvoir arrêter à tout moment.
- **Risque de collision :** une mauvaise valeur Z, de mauvaises dimensions de feuille ou de plateau, ou un support mal monté peuvent endommager le stylo, le support, la buse, le plateau chauffant ou la plaque. Toujours déterminer et vérifier les valeurs Z prudemment, par le haut.
- **Découpe :** la lame est tranchante, risque de coupure au montage, au démontage et au réglage. Une mauvaise valeur Z peut enfoncer la lame dans le plateau. Toujours utiliser un support martyr et approcher Z par le haut. Les efforts latéraux sollicitent la tête : vitesse et accélération basses. Matériau fin uniquement.
- **Deuxième buse / accessoires :** sur les imprimantes à plusieurs buses ou outils, rien ne doit frotter sur le papier ou le stylo.
- **Buse et plateau restent froids.** Le G-code généré ne contient aucune commande de chauffe. Vérifie-le quand même dans le G-code et sur l'imprimante. Buse ou plateau chauds : risque de brûlure et d'incendie.
- **Pièces en mouvement :** ne pas mettre les mains dans la zone de travail pendant le fonctionnement. Risque de pincement. Tenir cheveux, vêtements et bijoux à distance.
- **Fixer solidement le porte-stylo** pour qu'il ne se détache pas pendant les mouvements. Il doit être adapté à l'imprimante et à la charge.
- **Vitesse et accélération basses.** Des valeurs élevées causent vibrations, lignes de mauvaise qualité et usure. Choisir un profil de vitesse calme sur l'imprimante (Silencieux/Standard) : les profils plus rapides peuvent écraser les valeurs du G-code.
- **Aucune garantie de fonctionnement ni de compatibilité.** Rien ne garantit que ton imprimante accepte les fichiers G-code bruts, qu'elle conserve sa position après le homing, ni que le procédé fonctionne avec ton firmware. Une mise à jour du firmware peut changer le comportement.
- **Garantie :** utiliser une imprimante en dehors de son usage prévu peut affecter la garantie du fabricant. C'est à toi de le vérifier auprès du fabricant ou du revendeur.
- **Contenus de tiers :** ne charge que des SVG sur lesquels tu as les droits nécessaires. Tu es responsable de ce que tu traces.
- **Coupure de courant, bourrage, dysfonctionnement :** au moindre signe anormal (bruit, glissement, mouvement inattendu), arrêter immédiatement et éteindre l'imprimante.
- **Tenir enfants et animaux** à l'écart de l'imprimante en fonctionnement.
- **Le G-code généré doit être vérifié sous ta responsabilité avant le lancement.** La simulation dans l'aperçu ne remplace pas ce contrôle.

---

## Avertissement (utilisation à tes risques)

1. **Aucune garantie.** Ce programme et tous les contenus associés (logiciel, guide, consignes) sont fournis gratuitement, « en l'état » (« as is »), sans aucune garantie expresse ou implicite, notamment d'exactitude, d'exhaustivité, d'absence d'erreur, d'adéquation à un usage particulier ou de disponibilité.
2. **Utilisation à tes risques.** L'utilisation du programme (dessin et découpe), la génération, le transfert et l'exécution de G-code ainsi que toute modification ou utilisation détournée d'une imprimante 3D se font entièrement à tes risques. Tu es seul responsable de la vérification du G-code, de l'utilisation sûre de ton imprimante et de toutes les précautions de sécurité.
3. **Limitation de responsabilité.** Dans la mesure permise par la loi, la responsabilité des auteurs est exclue pour tout dommage résultant de l'utilisation ou de l'impossibilité d'utiliser le programme ou le guide, notamment les dommages aux imprimantes, accessoires, porte-stylos, lames et porte-lames, pièces ou autres biens, la perte de données, les dommages indirects, le manque à gagner et la perte de garantie.
4. **Limites légales.** Cette exclusion ne s'applique pas lorsque la loi impose une responsabilité, notamment en cas de faute intentionnelle ou lourde, d'atteinte à la vie, à l'intégrité physique ou à la santé, ou de responsabilité du fait des produits défectueux.
5. **Pas de conseil.** Les consignes sont des recommandations générales d'expérience et de sécurité, pas un conseil professionnel. Elles ne remplacent ni le manuel et les consignes de sécurité du fabricant de l'imprimante, ni ta propre vigilance.
6. **Aucun lien avec les fabricants.** Projet amateur, privé et non officiel. Il n'a aucun lien avec Bambu Lab, Creality ou Dagoma, qui ne le soutiennent ni ne le vérifient. « Bambu Lab », « X2D », « A1 mini », « Ender » et « DiscoEasy » sont des marques de leurs propriétaires respectifs, citées uniquement pour décrire la compatibilité.
7. **Responsabilité des contenus.** Tu es responsable des SVG que tu charges et des dessins produits (droits d'auteur, droits des marques, etc.).
8. **Divisibilité.** Si une disposition de cet avertissement est invalide en tout ou partie, les autres restent applicables.

En utilisant le programme, tu acceptes ces conditions. Si tu ne les acceptes pas, ne l'utilise pas.

La version originale allemande du README et de l'avertissement est disponible dans le [dépôt d'origine](https://github.com/addicted2create/Stiftplotter).

---

## Hébergement (Docker / Dockhand)

L'appli est une page statique unique : aucun backend ni volume. Elle n'a pas non plus de donnée côté serveur.

```bash
docker compose up -d --build
curl -s localhost:8590/healthz   # -> ok
```

- **Dockhand** : créer une *git stack* pointant sur ce dépôt (`compose.yaml` à la racine). Port publié : `STIFTPLOTTER_PORT` (8590 par défaut).
- **Nginx Proxy Manager** : proxy host `plotter.giffard.ovh` → `http://192.168.1.190:8590`, certificat Let's Encrypt. L'HTTPS est aussi un prérequis pour un futur envoi direct via Web Serial.
- Le conteneur tourne sans privilèges (`nginx-unprivileged`, `read_only`, `cap_drop: ALL`). La CSP n'autorise aucun appel réseau sortant (`connect-src 'none'`).

---

## Licence

MIT – voir [LICENSE](LICENSE). Copyright (c) addicted2create. La version française conserve la licence et l'attribution d'origine.
