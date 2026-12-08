# CleanLite

Utilitaire de nettoyage prudent pour Windows 10 et 11, inspiré de CCleaner. Il est écrit en Python avec tkinter, sans dépendance externe, et n'accède jamais au réseau, donc aucune télémétrie.

![Page Nettoyeur après analyse](docs/apercu.png)

*Page Nettoyeur après une analyse (capture de développement, données d'exemple).*

## Installation (Windows)

```powershell
git clone https://github.com/alexandreromanini/CleanLite.git
cd CleanLite
powershell -ExecutionPolicy Bypass -File install.ps1
```

Il faut Python 3.11 ou plus récent, qu'on peut installer avec `winget install -e --id Python.Python.3.12` (ouvrez ensuite un nouveau terminal). Le script crée un raccourci **CleanLite** sur le Bureau et dans le menu Démarrer. Sans Git, téléchargez le ZIP depuis GitHub (bouton « Code », puis « Download ZIP »), décompressez-le et lancez `install.ps1` depuis ce dossier.

Pour désinstaller, lancez `powershell -ExecutionPolicy Bypass -File uninstall.ps1`. Si vous voulez un exécutable autonome, `build_exe.ps1` produit `dist\CleanLite.exe`.

## Fonctionnalités

| Page | Rôle |
|---|---|
| Nettoyeur | Temporaires, corbeille, caches de Chrome, Edge, Brave et Firefox (cookies et historique décochés par défaut), miniatures, DNS, rapports d'erreur, journaux, cache Windows Update, cache des polices, éléments récents. « Analyser » montre la taille récupérable, « Nettoyer » le total libéré. |
| Démarrage | Clés Run (HKCU et HKLM), dossier Démarrage et tâches planifiées. On peut les activer ou les désactiver, jamais les supprimer. |
| Programmes | Liste les programmes du registre en lecture seule et lance le désinstalleur officiel. |
| Analyse disque | Plus gros dossiers et fichiers d'un lecteur, en arrière-plan. |
| Doublons | Compare la taille, puis l'empreinte blake2b. Les doublons partent uniquement à la corbeille, et les dossiers système sont exclus. |
| Options | Mode simulation, nettoyage hebdomadaire planifié, journal, relance en administrateur. |

## Sécurité

- Avant chaque suppression, CleanLite vérifie que le chemin **résolu** (liens, jonctions, `..`) se trouve sous un dossier autorisé de la liste blanche.
- Le mode simulation est activé au premier lancement, et un vrai nettoyage demande toujours une confirmation.
- Les fichiers verrouillés sont ignorés et comptés. Si un navigateur est ouvert, CleanLite le signale.
- Il tourne en utilisateur standard. Les catégories qui demandent les droits admin sont grisées, avec un bouton « Relancer en administrateur ».
- Le journal se trouve dans `%LOCALAPPDATA%\CleanLite\log.txt`.
- Certaines fonctions manquent exprès, comme le nettoyeur de registre, les pilotes, les services, l'effacement de l'espace libre ou le « boost ».

## Développement

```bash
python3 tests/test_safety.py      # tests de sécurité, exécutables aussi sous Linux
```
