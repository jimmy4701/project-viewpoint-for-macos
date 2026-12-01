# Project Viewpoint sur Mac Apple Silicon (Project Zomboid 42.22)

> 🇬🇧 Want an english version ? Read the [README.md](README.md)

Ce guide explique, étape par étape, comment faire tourner **Project Viewpoint** (la vue à la première personne) sur **Project Zomboid Build 42.22** avec un **Mac Apple Silicon** (M1 ou plus récent).

> Ce guide explique seulement comment combiner des mods existants du Steam Workshop. Il ne contient et ne redistribue aucun fichier de mod. Tout le mérite revient aux auteurs des mods cités dans les [Crédits](#crédits).

---

## Pourquoi Viewpoint plante sur Mac

Viewpoint utilise une version récente d'OpenGL (4.3 à 4.5, avec des compute shaders et des tampons de stockage GPU). macOS s'arrête à **OpenGL 4.1**. Avec Viewpoint seul, le jeu plante donc au chargement d'une partie, et le log affiche :

```
[Viewpoint] settings window off after an error: java.lang.IllegalStateException: Failed to compile shader:
ERROR: 0:1: '' :  version '130' is not supported
```

**Viewpoint on Metal** règle le problème en faisant tourner le rendu de Viewpoint sur **Metal**, l'API graphique d'Apple, au lieu d'OpenGL. Viewpoint 0.1.7 l'a cassé, et un **patch de compatibilité** non officiel le remet en état de marche.

### Configuration qui fonctionne

| Composant | Version |
|---|---|
| Mac | Apple Silicon (testé sur M3, macOS 26.5.1) |
| Project Zomboid | 42.22.2 |
| Project Viewpoint | 0.1.7 |
| Viewpoint on Metal | 0.1.3 |
| Patch de compatibilité Viewpoint 0.1.7 | dernière version (1.0.1 au moment de l'écriture) |
| ZombieBuddy | 2.3.4 |

Les Mac Intel ne sont pas pris en charge.

---

## 1. Retirer les anciens correctifs Mac (important)

Si tu as déjà essayé d'autres correctifs pour Mac, **désabonne-toi**. Ils modifient eux aussi Viewpoint et entrent en conflit avec Viewpoint on Metal, ce qui provoque du clignotement, des écrans noirs ou des crashs :

- **VPMac - Project Viewpoint for Mac** (Workshop `3827015893`)
- **Project Viewpoint - Patch for Mac** de xiveboy (Workshop `3812168749`)

Si tu n'as jamais lancé l'installeur du Patch for Mac, le désabonnement suffit. Si tu l'as lancé, utilise d'abord son option de restauration.

Se désabonner de VPMac ne suffit pas toujours : ZombieBuddy peut continuer à le précharger à chaque lancement. Voir [Supprimer le préchargement de VPMac](#supprimer-le-préchargement-de-vpmac).

---

## 2. S'abonner aux mods

Abonne-toi à ces quatre mods sur le Steam Workshop :

| Mod | ID Workshop | Lien |
|---|---|---|
| ZombieBuddy | `3619862853` | [Page Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853) |
| Project Viewpoint | `3809306528` | [Page Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528) |
| Viewpoint on Metal (macOS, Apple Silicon) | `3823866661` | [Page Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3823866661) |
| Viewpoint on Metal - Viewpoint 0.1.7 compatibility patch | `3843535120` | [Page Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3843535120) |

Attends que Steam ait fini de les télécharger.

---

## 3. Installer ZombieBuddy à la main (une seule fois sur macOS)

ZombieBuddy doit se lancer comme agent Java, ce qui demande deux étapes manuelles sur macOS.

### 3.1 Copier `ZombieBuddy.jar` dans le dossier du jeu

Lance cette commande dans le Terminal :

```bash
cp "$HOME/Library/Application Support/Steam/steamapps/workshop/content/108600/3619862853/mods/ZombieBuddy/libs/ZombieBuddy.jar" "$HOME/Library/Application Support/Steam/steamapps/common/ProjectZomboid/Project Zomboid.app/Contents/Java/"
```

### 3.2 Ajouter les options de lancement

Dans Steam, clic droit sur **Project Zomboid** > **Propriétés** > **Général** > **Options de lancement**, puis saisis :

```
-javaagent:ZombieBuddy.jar -Dvpshim.overlay=sync --
```

- `-javaagent:ZombieBuddy.jar` charge ZombieBuddy.
- `-Dvpshim.overlay=sync` évite un **écran noir** fréquent en vue à la première personne (voir [Dépannage](#dépannage)).
- Le `--` final est obligatoire.

> Une mise à jour Steam ou la **vérification de l'intégrité des fichiers du jeu** peut supprimer `ZombieBuddy.jar`. Si les mods ne se chargent plus, refais l'étape 3.1.

---

## 4. Activer les mods et régler l'ordre de chargement

1. Lance Project Zomboid.
2. Crée une **nouvelle partie**, ou ouvre la liste des mods de ta sauvegarde, et active ces quatre mods :
   - ZombieBuddy
   - Project Viewpoint
   - Viewpoint on Metal
   - Viewpoint on Metal - Viewpoint 0.1.7 compatibility patch
3. Va dans **Mods** > **Load order** et clique sur **Auto sort**. Le **patch de compatibilité doit être chargé au-dessus de Viewpoint on Metal**. Si l'ordre est mauvais, un avertissement apparaît dans le menu principal et Viewpoint on Metal tourne sans le patch.

---

## 5. Autoriser le code Java dans ZombieBuddy

Au premier lancement, puis après chaque mise à jour d'un mod, ZombieBuddy te demande d'autoriser son code Java. Coche **Allow** pour Viewpoint, Viewpoint on Metal et le patch, puis **Save decisions**. C'est normal.

---

## 6. Jouer

1. Charge ta partie. **Essaie d'abord sur une nouvelle sauvegarde.**
2. Au premier lancement, Viewpoint ouvre sa fenêtre de configuration. Suis les étapes.
3. Appuie sur **O** pour passer à la première personne.
4. Pour ouvrir les réglages de Viewpoint, appuie sur **Suppr** (**fn + Suppr** sur un clavier de MacBook).

La fenêtre de configuration ne s'affiche qu'une fois. Pour changer les réglages ensuite, passe par la touche Suppr.

### Réglages conseillés

- **Flou de mouvement** (Motion blur) : désactivé
- **Upscaling MetalFX** : activé (onglet **Metal**). Il peut être changé en cours de partie.

---

## 7. Vérifier que tout est chargé

Après un lancement, ouvre `~/Zomboid/console.txt` et cherche :

```
[VPMetalPatch] applied: 66 patched classes ahead of Viewpoint on Metal 0.1.3
```

Tu peux faire la recherche depuis le Terminal :

```bash
grep -E "VPMetalPatch|vpshim|VPMac|PZMac41Bridge" ~/Zomboid/console.txt
```

- `[VPMetalPatch] applied` → le patch est actif. ✅
- `vpshim.overlay=sync` → ton option de lancement est active. ✅
- Une ligne contenant `VPMac` ou `PZMac41Bridge` → un ancien correctif Mac se charge encore. ❌ Voir [Supprimer le préchargement de VPMac](#supprimer-le-préchargement-de-vpmac).

Tu peux ignorer la ligne `[ZB] [!] class viewpoint.Main: error invoking main(): java.lang.reflect.InvocationTargetException`. Elle apparaît à chaque lancement, et d'autres joueurs la signalent aussi.

---

## 8. Optionnel : add-ons Viewpoint (exemple de configuration)

Voici les add-ons Viewpoint que j'utilise en plus des quatre mods obligatoires, avec exactement cette configuration (M3, PZ 42.22.2, Viewpoint on Metal + patch). Aucun n'est obligatoire. Ajoute-les un par un : si l'un d'eux pose problème avec Metal, tu sauras lequel.

| Mod | ID Workshop | Ce qu'il fait |
|---|---|---|
| [6301 3D models for Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3810302175) | `3810302175` | Modèles 3D Voxel Studio pour la vue à la première personne. Nécessaire pour *3D Fences and Gates*. |
| [3D Curtains & Blinds for Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3818873810) | `3818873810` | Rideaux, stores, draps, rabats de tente et auvents en vraie 3D. |
| [3D Windows for Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3820833348) | `3820833348` | Les fenêtres du jeu en vraies fenêtres 3D. |
| [Project Viewpoint: TREE in 3D](https://steamcommunity.com/sharedfiles/filedetails/?id=3813172420) | `3813172420` | Arbres en 3D près du joueur : 11 espèces, saisons, vent, neige, chute des feuilles. |
| [Viewpoint 3D Fences and Gates - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3813723091) | `3813723091` | Clôtures, portails et rambardes en 3D. F8 bascule entre les modèles d'origine et les nouveaux. |
| [[Viewpoint] Low Poly Bushes & Plants](https://steamcommunity.com/sharedfiles/filedetails/?id=3834579552) | `3834579552` | Modèles low-poly de buissons et de plantes, faits par la communauté. |
| [Viewpoint - Roofs (WIP)](https://steamcommunity.com/sharedfiles/filedetails/?id=3817294484) | `3817294484` | Un autre jeu de toits 3D (en cours de développement). |
| [OldPoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3815999052) | `3815999052` | Add-on Viewpoint, annoncé compatible avec PZ 42.22 et Viewpoint 0.1.7. |
| [Viewpoint: Living Props](https://steamcommunity.com/sharedfiles/filedetails/?id=3840916373) | `3840916373` | Les objets dont le sprite change selon leur état (cônes de signalisation, etc.) changent aussi en 3D. |
| [Viewpoint Compass](https://steamcommunity.com/sharedfiles/filedetails/?id=3815014026) | `3815014026` | Une boussole personnalisable, alignée sur la caméra. |

Ma partie utilise aussi deux mods sans rapport avec Viewpoint : [Survivor Briefing](https://steamcommunity.com/sharedfiles/filedetails/?id=3808944882) (`3808944882`) et [Proper Ragdolls](https://steamcommunity.com/sharedfiles/filedetails/?id=3821280085) (`3821280085`).

---

## Dépannage

### Tout ce que dessine Viewpoint est noir

L'interface et la vue isométrique s'affichent normalement, mais la première personne, la troisième personne et les fenêtres de Viewpoint sont entièrement noires.

→ Vérifie que `-Dvpshim.overlay=sync` est bien dans tes options de lancement (étape 3.2). Avec cette option, le log indique `overlay mode 1` au lieu de `overlay mode 2`.

### Les zombies clignotent, s'étirent ou recouvrent l'écran / la vue lointaine clignote

1. **Vérifie qu'aucun ancien correctif Mac ne se charge** (section 7). Faire tourner VPMac en même temps que Viewpoint on Metal provoque des bugs d'affichage.
2. Dans les réglages de Viewpoint (**Suppr**) > **Advanced** > **World**, désactive :
   - **Far zombies drawn from baked clips, their skeletons not evaluated**
   - **Near zombies posed on the graphics card**

   Tu peux aussi faire ce changement jeu fermé, dans `~/Zomboid/viewpoint-live.properties` :
   ```
   lod.bakedPoses=false
   lod.livePoses=false
   ```

### Supprimer le préchargement de VPMac

ZombieBuddy garde la liste des mods à charger en avance dans `~/.zombie_buddy/config.json`. Si VPMac y figure encore, il se lance à chaque démarrage, même s'il n'est plus dans ta liste de mods.

1. Quitte le jeu.
2. Sauvegarde le fichier :
   ```bash
   cp ~/.zombie_buddy/config.json ~/.zombie_buddy/config.json.bak
   ```
3. Ouvre `~/.zombie_buddy/config.json` dans un éditeur de texte et retire l'entrée `"VPMac": { ... }` de `preload_mods`, pour obtenir :
   ```json
   "preload_mods": {},
   ```
   Garde les autres entrées si tu en as ajouté volontairement.
4. Désabonne-toi de VPMac et du Patch for Mac (section 1).

### Le jeu plante toujours avec `version '130' is not supported`

Viewpoint se charge sans Viewpoint on Metal. Vérifie que :
- `ZombieBuddy.jar` est bien dans le dossier du jeu (étape 3.1) et que les options de lancement sont en place (étape 3.2) ;
- les quatre mods sont activés dans la liste de mods **de ta sauvegarde**, pas seulement dans le menu principal ;
- tu as autorisé les mods dans ZombieBuddy (étape 5).

### Le patch ne marche plus après une mise à jour

Le patch de compatibilité ne s'active qu'avec **Viewpoint on Metal 0.1.3**. Si Viewpoint on Metal est mis à jour, le patch se désactive tout seul (cherche `[VPMetalPatch]` dans `console.txt`) jusqu'à la sortie d'une version adaptée. Si Viewpoint on Metal prend officiellement en charge Viewpoint 0.1.7, utilise-le sans le patch.

---

## Limites connues

- **L'herbe, les particules GPU, les gouttes sur les vitres et les ombres de contact restent désactivées.** Elles demandent des compute shaders, que Viewpoint on Metal ne prend pas en charge.
- Les performances dépendent de la puce. Les joueurs annoncent environ 55 FPS sur M5, environ 60 FPS sur M1 Pro, et des performances « correctes » sur M3 Pro.
- Ce sont des mods **non officiels** qui exécutent du code Java. Tu les utilises à tes risques, garde des sauvegardes de tes parties.
- **Viewpoint - Visible Loot** est un resource pack désactivé par défaut. Active-le dans **Suppr** > **Graphics** > **Resource Packs**.

---

## Désinstaller

1. Désactive Viewpoint on Metal et le patch de compatibilité, ou désabonne-toi.
2. Pour retirer complètement ZombieBuddy, supprime `ZombieBuddy.jar` de `Project Zomboid.app/Contents/Java/` et vide les options de lancement.

---

## Crédits

- **Project Viewpoint** : par son auteur ([Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528))
- **Viewpoint on Metal** : par Chipi Barijho ([Workshop](https://steamcommunity.com/workshop/filedetails/?id=3823866661))
- **Patch de compatibilité Viewpoint 0.1.7** : par Hanuman ([Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3843535120))
- **ZombieBuddy** : par son auteur ([Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853))
- La correction de l'écran noir (`-Dvpshim.overlay=sync`) et les réglages contre le clignotement des zombies viennent des commentaires de joueurs sur la page Workshop du patch.

Ce guide n'est affilié à aucun de ces auteurs, ni à The Indie Stone. Signale les bugs des mods sur leurs pages Workshop respectives.
