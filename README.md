# MylOS · Applications

Ce dépôt est destiné au **Myl Store** et aux commandes **mypkg** et **mylpkg**. Les deux interfaces utilisent un catalogue commun et les mêmes applications Python. Les [mises à jour du système](https://github.com/MylQuidt/mylos-updates) sont distribuées séparément.

## Distribution

Les [publications](https://github.com/MylQuidt/mylos-packages/releases) hébergent les fichiers `.mylpkg` versionnés. Le catalogue associe à chaque version un nom, des dépendances, les permissions demandées, une taille et une empreinte SHA-256. Une signature Ed25519 protège le catalogue.

Compare l’empreinte de la [clé publique de distribution](keys/packages.pub) à celle d’une installation de confiance.

```text
SHA256:JX5svXC+HVExj3ZBEZknp6+63gdy4344rHnTpZDd/Do
```

## En cas de problème

Indique la version de MylOS, le nom et la version de l’application et les étapes nécessaires pour reproduire le problème dans les [tickets](https://github.com/MylQuidt/mylos-packages/issues). Les tickets et le contenu du dépôt sont publics. Garde tes documents, tes codes d’accès et tes clés privées sur ton ordinateur.
