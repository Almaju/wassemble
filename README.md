# Wassemble

Un éditeur visuel de workflows dont chaque nœud est une fonction d'un composant WebAssembly, écrit en Canon de bout en bout.

## Télécharger

La CI construit l'app desktop à chaque push sur la branche par défaut et la publie dans la release [`latest`](https://github.com/Almaju/wassemble/releases/tag/latest) :

- macOS Apple Silicon : [wassemble-aarch64-apple-darwin.tar.gz](https://github.com/Almaju/wassemble/releases/download/latest/wassemble-aarch64-apple-darwin.tar.gz)
- macOS Intel : [wassemble-x86_64-apple-darwin.tar.gz](https://github.com/Almaju/wassemble/releases/download/latest/wassemble-x86_64-apple-darwin.tar.gz)
- Linux x86_64 : [wassemble-x86_64-unknown-linux-gnu.tar.gz](https://github.com/Almaju/wassemble/releases/download/latest/wassemble-x86_64-unknown-linux-gnu.tar.gz) (il faut WebKitGTK 4.1)
- Windows x86_64 : [wassemble-x86_64-pc-windows-msvc.zip](https://github.com/Almaju/wassemble/releases/download/latest/wassemble-x86_64-pc-windows-msvc.zip)

Décompresse l'archive, puis lance `wassemble/wassemble`. Sur macOS, l'app n'est pas signée : la première fois, lance `xattr -dr com.apple.quarantine wassemble` (ou ouvre-la par clic droit, puis Ouvrir).

## Développer

Il faut canon 0.5.0 ou plus (la nouvelle syntaxe) : `canon upgrade` met à jour la version stable.

```sh
canon run .        # ouvre Wassemble dans une fenêtre
canon run . --addr 127.0.0.1:8080   # ou dans le navigateur
canon test src
```

- **L'éditeur** (`src/web.can`) est une app web Canon. Elle s'appuie sur le paquet [`flow`](https://github.com/Almaju/canon-packages/tree/main/flow) pour le graphe (glisser, relier, zoomer) et sur [`kit`](https://github.com/Almaju/canon-packages/tree/main/kit) pour le style. Un nœud s'appelle `composant/fonction`, par exemple `encoding/base64-encoded`.
- **Le serveur** (`src/server.can`) reçoit le plan au clic sur « Lancer ». Il exécute les nœuds dans l'ordre des liens. Pour chacun, il télécharge le composant (`<origine>/<composant>/<composant>.wasm`) et appelle sa fonction dans `canon:sandbox` (`Called`). Les arguments et le résultat passent en JSON, et le nœud peut faire des requêtes HTTP sortantes, sans fichiers ni environnement.
- **Les entrées d'un nœud** sont un tableau JSON. Laissé vide, il reçoit les sorties des nœuds reliés, dans l'ordre des liens. Un élément `"$id"` est remplacé par la sortie du nœud `id`. Si un nœud amont échoue, le nœud aval est sauté.
- **Les secrets** ne sont jamais dans le workflow : un élément `"$env:NOM"` des entrées est remplacé, au lancement, par la variable `NOM` de l'environnement de Wassemble (texte vide si elle manque). Par exemple, pour lister les issues d'un dépôt : `["almaju/canon", "$env:GITHUB_TOKEN"]` sur un nœud `github/issues`, Wassemble lancé avec `GITHUB_TOKEN=… canon run .`.
- **L'origine des composants** est `https://almaju.github.io/canon-packages` par défaut : le site de canon-packages publie le composant de chaque paquet. On peut la changer avec `WASSEMBLE_COMPONENTS=http://…`.
- La section « Workflow » montre le même graphe au format JSON de wassemble/core.

