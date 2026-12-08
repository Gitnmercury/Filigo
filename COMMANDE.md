# Philippine en ligne de commande

Même moteur et mêmes protections que la fenêtre : aucun réseau, l'original n'est jamais modifié, aucun fichier existant
n'est remplacé.

- **Windows** : `philippine-cli.exe`, dans le dossier d'installation (par défaut `%LOCALAPPDATA%\Programs\Philippine`).
- **Linux** (`.deb`) : `philippine`. Avec au moins une option, c'est la ligne de commande ; avec des fichiers seuls, la
  fenêtre s'ouvre.

## Exemples

Windows (PowerShell) :

```powershell
& "$env:LOCALAPPDATA\Programs\Philippine\philippine-cli.exe" carte.jpg -d "Agence Exemple" -m "dossier de location"
```

Linux :

```sh
philippine fiche1.pdf fiche2.pdf -d "Banque Exemple" -m "demande de crédit" -o copies/
philippine contrat.docx -t "Spécimen - ne pas diffuser" --couleur rouge --opacite 40
```

Chaque copie écrite est affichée, une par ligne, sur la sortie standard ; les messages vont sur la sortie d'erreur.

## Options

| Option | Rôle | Sans l'option |
|---|---|---|
| `-d`, `--destinataire` / `-m`, `--motif` | composent « Copie remise à … pour … le … » | au moins l'un des deux, ou `-t` |
| `-t`, `--texte` | texte libre, à la place des deux précédents | |
| `--sans-date` | sans la date du jour | date écrite |
| `-o`, `--sortie` | nouveau fichier `.pdf` `.jpg` `.png`, ou dossier existant | à côté de l'original, `<nom>_filigrane` |
| `--couleur` | `bleu`, `rouge`, `gris`, `noir` | `bleu` |
| `--opacite` | 10 à 80 (pour cent) | 30 |
| `--taille` | `petit`, `moyen`, `grand` | `moyen` |
| `--angle` | inclinaison en degrés | 30 |
| `--rotation` | 0, 90, 180, 270 | 0 |
| `--pdf` | PDF même pour une photo | une photo reste une image |
| `--sans-trame` | sans la trame fine de sécurité | trame présente |
| `-V`, `--version` / `-h`, `--help` | version, aide | |

La langue (français ou anglais) est celle choisie dans l'application ; les noms des options restent en français.

## Codes de sortie

| Code | Sens |
|---|---|
| 0 | toutes les copies sont écrites |
| 1 | au moins un document n'a pas pu être filigrané (illisible, mot de passe, ressource extérieure, conversion) ; les autres sont écrits |
| 2 | ligne de commande incorrecte, rien n'est écrit |
| 3 | fichier d'entrée introuvable ou format non pris en charge, rien n'est écrit |
| 4 | le fichier de sortie existe déjà, rien n'est écrit |
| 130 | interrompu (Ctrl + C) |

Sans `-o`, ou avec un dossier, un nom déjà pris reçoit `_1`, `_2`…

## Limites

- Pas de zones masquées en ligne de commande : sans aperçu, on ne peut pas vérifier qu'elles tombent au bon endroit.
  Utilisez la fenêtre.
- La réunion de plusieurs documents différents en un seul PDF se fait dans la fenêtre.
- La commande n'ajoute pas Philippine au `PATH` de Windows.
- Votre terminal peut garder les commandes tapées (destinataire, motif, noms de fichiers).
