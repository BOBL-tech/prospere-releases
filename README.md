# Prospere — Releases

Releases officielles de [Prospere](https://github.com/BOBL-tech/prospere), outil de prospection B2B multi-canal.

## Installation

```bash
# Télécharger la dernière release et installer
curl -fsSL https://api.github.com/repos/BOBL-tech/prospere-releases/releases/latest \
  | grep "browser_download_url.*tar.gz" \
  | cut -d '"' -f 4 \
  | xargs curl -fSL -o Prospere-latest.tar.gz
tar xzf Prospere-latest.tar.gz
bash install.sh
```

Ou télécharger le `.tar.gz` depuis la [page Releases](https://github.com/BOBL-tech/prospere-releases/releases), décompresser et lancer `bash install.sh`.

## Changelog

Voir le [CHANGELOG](https://github.com/BOBL-tech/prospere-releases/releases) dans les notes de chaque release.
