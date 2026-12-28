# MylOS · Applications

Le **Myl Store** et les commandes **mypkg** et **mylpkg** de MylOS partagent le même catalogue signé. Ces programmes fonctionnent à partir de **MylOS 0.6.0**. Les [mises à jour du système](https://github.com/MylQuidt/mylos-updates) sont distribuées séparément.

## À découvrir

| [Nuancier](packages/nuancier/package.json) | [Orbites](packages/orbites/package.json) |
| --- | --- |
| [![Une palette dans Nuancier](packages/nuancier/assets/apercu.png)](packages/nuancier/assets/apercu.png) | [![Expérience gravitationnelle dans Orbites](packages/orbites/assets/apercu.png)](packages/orbites/assets/apercu.png) |
| Crée des palettes, vérifie les contrastes et exporte en PNG ou JSON. | Lance des planètes, suis les trajectoires et compare les énergies. |
| **[Éclats](packages/eclats/package.json)** | **[Minuteur](packages/minuteur/package.json)** |
| [![Grille de prismes d’Éclats](packages/eclats/assets/apercu.png)](packages/eclats/assets/apercu.png) | [![Séance de travail avec Minuteur](packages/minuteur/assets/apercu.png)](packages/minuteur/assets/apercu.png) |
| Pivote les prismes pour relier chaque cristal à la source. Un défi différent chaque jour. | Alterne séances et pauses et garde ton historique dans un journal exportable. |
| **[Carnet](packages/carnet/package.json)** | **[Ondes](packages/ondes/package.json)** |
| [![Lecture d’une note dans Carnet](packages/carnet/assets/apercu.png)](packages/carnet/assets/apercu.png) | [![Oscilloscope et analyse de fréquences dans Ondes](packages/ondes/assets/apercu.png)](packages/ondes/assets/apercu.png) |
| Recherche dans tes notes Markdown et exporte en HTML, PDF ou Word. | Compare deux signaux, observe leurs harmoniques et exporte en WAV ou CSV. |

La bibliothèque Python **[Prisme](packages/prisme/package.json)** s’installe automatiquement avec Nuancier. Tu peux aussi la déclarer dans les dépendances de ton projet.

## Lire un tableau avec Relevés

[Relevés](packages/releves/package.json) ouvre les fichiers CSV, TSV, XLSX et MYLS. Compare deux séries, inspecte la moyenne mobile et exporte le résultat en PDF ou PNG. L’exemple solaire utilise des données fictives.

[![Exemple solaire dans Relevés](packages/releves/assets/apercu.png)](packages/releves/assets/apercu.png)

Lance `mypkg install releves`, puis sélectionne un fichier dans **Fichiers** et appuie sur **Ctrl + Maj + O**. Depuis le Terminal, `mypkg open /home/mesures.csv` présente le même choix. La lecture du document est accordée après confirmation. L’export demande une destination séparée.

Dans une copie du projet ouverte avec **Voir le code**, F8 vérifie les calculs et Ctrl + F5 permet d’essayer un autre tableau. La [première version](https://github.com/MylQuidt/mylos-packages/releases/tag/releves-v1.0.0) a été empaquetée dans Myl Code, transmise au PC par Passerelle puis signée via le catalogue.

## Installer et lancer

Dans le Myl Store, choisis une application, lis ses permissions et clique sur **Installer**. Depuis le terminal, ces commandes installent Carnet et Nuancier avec leurs dépendances puis ouvrent Carnet.

```text
mypkg info carnet
mypkg install carnet nuancier
mylpkg verify
mypkg run carnet
```

Pour récupérer les nouveautés, connecte MylOS au réseau, lance `mypkg update` puis `mypkg upgrade`. L’installation utilise le catalogue à jour et les archives locales quand elles sont disponibles. `mypkg history` donne le journal et `mypkg rollback` revient à la génération précédente des programmes. Les documents restent distincts des versions installées.

## Étudier une application et publier la tienne

1. Sur la fiche d’une application installée, choisis **Voir le code** ou **Copier dans Myl Code**. Tu travailles sur une copie dans tes projets.
2. Choisis ton identifiant, modifie le programme, lance-le avec **F5** et exécute ses tests avec **F8**. **F1** ouvre la référence locale.
3. Depuis Myl Code, prépare ton paquet et inspecte la liste des fichiers. Les sources Python, images et autres ressources jointes seront lisibles publiquement.
4. Si tu gères ce dépôt et sa clé, envoie le paquet au lanceur par la Passerelle ou récupère le fichier `.mylpkg` sur ton poste. Vérifie le contenu et confirme la publication depuis le PC. Les clés demeurent sur le poste de publication.

## Distribution et vérification

Les [publications](https://github.com/MylQuidt/mylos-packages/releases) hébergent les fichiers `.mylpkg` versionnés. Chaque archive renferme le code Python et son manifeste. Le [catalogue stable](catalog/stable.json) associe chaque version à ses dépendances, permissions, taille et empreinte SHA-256. L’installation vérifie la signature Ed25519 du catalogue, puis le contenu de l’archive. Les canaux [testing](catalog/testing.json) et [experimental](catalog/experimental.json) sont séparés du canal stable.

Compare l’empreinte de la [clé publique de distribution](keys/packages.pub) à celle d’une installation de confiance.

```text
SHA256:JX5svXC+HVExj3ZBEZknp6+63gdy4344rHnTpZDd/Do
```

## En cas de problème

Indique la version de MylOS, le nom et la version de l’application et les étapes nécessaires pour reproduire le problème dans les [tickets](https://github.com/MylQuidt/mylos-packages/issues). Les tickets et le contenu du dépôt sont publics. Garde tes documents, tes codes d’accès et tes clés privées sur ton ordinateur.
