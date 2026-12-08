# Extensions Chrome perso – installeur

Installe et met à jour mes extensions Chrome dans `~/Extensions Perso`, via le raccourci macOS **Extensions Perso** :

```
curl -fsSL "https://raw.githubusercontent.com/belotte55/extensions-perso-installer/main/install.sh?t=$(date +%s)" | bash
```

Chaque lancement télécharge la dernière release (`extension.zip`) de chaque dépôt listé dans `EXTS` (`install.sh`). Les extensions déjà chargées se rechargent seules dans la minute.
