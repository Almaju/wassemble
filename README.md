# Wassemble

Un éditeur visuel de workflows dont chaque nœud est une fonction d'un composant WebAssembly, écrit en Canon de bout en bout.

```sh
canon run .        # http://127.0.0.1:8080
```

- **L'éditeur** (`src/web.can`) est une app web Canon. Elle s'appuie sur le paquet [`flow`](https://github.com/Almaju/canon-packages/tree/main/flow) pour le graphe (glisser, relier, zoomer) et sur [`kit`](https://github.com/Almaju/canon-packages/tree/main/kit) pour le style. Un nœud s'appelle `composant/fonction`, par exemple `encoding/base64-encoded`.
- **Le serveur** (`src/server.can`) reçoit le plan au clic sur « Lancer ». Il exécute les nœuds dans l'ordre des liens. Pour chacun, il télécharge le composant (`<origine>/<composant>/<composant>.wasm`) et appelle sa fonction dans `canon:sandbox` (`Called`). Les arguments et le résultat passent en JSON, et le nœud peut faire des requêtes HTTP sortantes, sans fichiers ni environnement.
- **Les entrées d'un nœud** sont un tableau JSON. Laissé vide, il reçoit les sorties des nœuds reliés, dans l'ordre des liens. Un élément `"$id"` est remplacé par la sortie du nœud `id`. Si un nœud amont échoue, le nœud aval est sauté.
- **L'origine des composants** est `https://almaju.github.io/canon-packages` par défaut : le site de canon-packages publie le composant de chaque paquet. On peut la changer avec `WASSEMBLE_COMPONENTS=http://…`.
- La section « Workflow » montre le même graphe au format JSON de wassemble/core.

Il faut un `canon` qui inclut [canon#500](https://github.com/Almaju/canon/pull/500) (`canon upgrade` une fois qu'il est dans la nightly).
