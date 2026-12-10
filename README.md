# Module Kit

Un atelier MCP qui tourne chez vous : une interface locale, un graphe Neo4j, des archives chiffrées et des outils pour vos procédures et vos brouillons. Aucun compte Funesterie n’est nécessaire.

## Studio local : préversion 0.12.0-preview.5

**[Télécharger le ZIP complet (~ 467 Mo)](https://github.com/Funesterie/module-kit/releases/download/v0.12.0-preview.5/module-kit-0.12.0-preview.5-amd64.zip)** · [Notes de version, compagnon voix et empreintes SHA-256](https://github.com/Funesterie/module-kit/releases/tag/v0.12.0-preview.5)

Capture de fenêtre, plan personnel, diagnostic Logic Reduce / Zen et banc d’essai des commandes. Le compagnon Windows facultatif transcrit les WAV courts en français localement après installation du modèle. La grille de test ne pilote pas un jeu installé ; Killer Instinct/RomStation, Janus/Vivy hébergés et l’exécuteur A11/Codex distant ne sont pas inclus. Le Studio utilise le port **18822**.


## Archive Studio : préversion 0.12.0-preview.3

**[Voir la version Studio](https://github.com/Funesterie/module-kit/releases/tag/v0.12.0-preview.3)** · [Télécharger le ZIP complet (≈ 493 Mo)](https://github.com/Funesterie/module-kit/releases/download/v0.12.0-preview.3/module-kit-0.12.0-preview.3-amd64.zip)

Capture Windows ciblée, aperçu de fenêtre sans son, analyse de fichier locale et tâche de démo dans la vraie file. Le port local est **18822**. Quatre appels QFlush visuels et deux états d’agents locaux sont raccordés : pas de pilotage clavier/manette/souris ni de connexion à Janus, Vivy, Codex ou au superviseur A11.

## Essayer la nouvelle démo NOSSEN

**[Préversion 0.12 avec atelier démo](https://github.com/Funesterie/module-kit/releases/tag/v0.12.0-preview.1)** · [Télécharger le ZIP complet (≈ 492 Mo)](https://github.com/Funesterie/module-kit/releases/download/v0.12.0-preview.1/module-kit-0.12.0-preview.1-amd64.zip)

Dans l’atelier, cliquez sur **Lancer l’atelier démo** pour essayer Neo4j, Logic Reduce et Zen sans clé API. La préversion utilise un projet Docker séparé et le port **18812**. Sous Windows, le premier démarrage peut prendre environ une minute ; le lanceur affiche son avancement.

## Télécharger la préversion 0.11.1

**[Télécharger le ZIP complet 0.11.1 (≈ 492 Mo)](https://github.com/Funesterie/module-kit/releases/download/v0.11.1/module-kit-0.11.1-amd64.zip)** · [Notes de version et empreinte SHA-256](https://github.com/Funesterie/module-kit/releases/tag/v0.11.1)

Prenez `module-kit-0.11.1-amd64.zip` dans les fichiers de la version, pas l’archive « Source code » générée par GitHub : le ZIP complet contient déjà les deux images Docker.

## Premier démarrage

1. Sur **Windows x86-64**, ouvrez Docker Desktop en mode conteneurs Linux. Sur **Linux x86-64**, utilisez Docker Engine avec Compose. Prévoyez au moins 4 Go de mémoire pour Docker et plusieurs Go de disque.
2. Décompressez le ZIP. Sous Windows, double-cliquez sur `Installer.cmd`. Sous Linux, lancez `sh install.sh` depuis le dossier décompressé.
3. Dans l’atelier qui s’ouvre, choisissez un nom et cliquez sur **Installer mes modules**. Laissez **Logic Reduce** sélectionné pour l’essai ci-dessous.

Le moteur démarre sans connexions externes et l’atelier écoute sur cette machine (`127.0.0.1:18787` par défaut). Ne partagez ni le lien privé d’ouverture ni le fichier de connexion MCP : ils contiennent des jetons d’accès.

## Essayez Logic Reduce en deux minutes, une fois l’atelier démarré

Cliquez sur **Télécharger la connexion MCP**, puis importez le fichier dans un client qui prend en charge MCP Streamable HTTP et l’en-tête `Authorization`. Depuis le client, appelez directement l’outil `plan_reduce` avec ces arguments :

```json
{"steps":"scan repo + retry timeout + verify auth + run targeted test"}
```

Résultat attendu : **3 étapes conservées sur 4**. Le détour `retry timeout` est retiré ; la vérification d’authentification et le test sont conservés. L’outil traite le texte : il n’exécute pas la procédure et n’appelle aucun modèle ni aucune API externe.

Pas de client MCP sous la main ? Dans l’atelier, cliquez sur **Vérifier les fonctions locales** pour tester la réduction de plan, le chiffrement et la lecture du graphe local.

La documentation complète en français se trouve dans `docs/readme/README.fr.md` à l’intérieur du ZIP. Les intégrations externes sont facultatives et nécessitent vos propres accès ; aucun modèle ni crédit fournisseur n’est inclus.
