# Confidentialité de Philippine

**En bref : vos documents ne sont envoyés nulle part.** Pas de compte, pas de cloud, pas de télémétrie, pas
de publicité, pas de mise à jour automatique.

## Ce que le logiciel envoie sur Internet

Rien, hors la vérification de version que vous demandez (ci-dessous). Au démarrage, le logiciel coupe l'accès au réseau
de son propre programme.

Quand vous cliquez, et seulement alors, le logiciel peut ouvrir un autre programme : votre messagerie (adresse de
contact), votre navigateur (page web) ou l'explorateur de fichiers (dossier des copies ou des images à joindre).

## Mises à jour : seulement si vous le demandez

Le logiciel ne vérifie jamais seul s'il existe une version plus récente. Si vous choisissez Menu › Version (ou Menu › Versions et licence… ›
Vérifier les mises à jour), puis « Vérifier maintenant », il se connecte à GitHub (api.github.com), et à lui seul, pour lire
le numéro de la dernière version publiée. Il envoie le nom et la version du logiciel, comme toute demande à un site ;
GitHub voit votre adresse IP. Aucun document, nom ni destinataire n'est envoyé. La connexion est ouverte le
temps de cette vérification, puis refermée.

## Fichiers Word, OpenDocument et texte

Pour ces fichiers, le logiciel demande à Microsoft Word ou à LibreOffice, s'ils sont installés sur votre ordinateur,
de les convertir en PDF. Cette conversion se fait sur votre ordinateur. Word et LibreOffice sont des programmes
séparés, soumis à leurs propres réglages. Avant de leur confier un document, le logiciel retire d'une copie les liens
vers l'extérieur qu'il reconnaît (modèle joint, image liée) ou refuse le document ; cette précaution ne peut pas
garantir qu'ils n'appelleront jamais Internet. Les PDF et les photos n'utilisent ni Word ni LibreOffice.

## Ce qui est enregistré sur votre ordinateur

| Fichier | Contenu | Comment l'effacer |
|---|---|---|
| `.philippine.json` (dossier personnel) | réglages d'apparence : couleur, opacité, taille, thème, police, langue | supprimer le fichier |
| registre Windows, `HKCU\Software\Anthony BELKACEM EI\Philippine` | acceptation de la licence et dates des versions installées | désinstaller en répondant « Oui » à la question sur les réglages |

Le texte du filigrane n'est jamais enregistré dans les réglages. Philippine ne garde aucun historique de vos copies : celui des versions précédentes est effacé au premier lancement.
Un document Word ou texte converti est gardé en PDF, sans filigrane, dans le dossier temporaire de votre compte pendant la
session ; il est supprimé à la fermeture. Si le logiciel est interrompu (panne, arrêt de l'ordinateur), le reste est
supprimé à son prochain démarrage (au bout d'un jour pour les restes d'une version antérieure à la 1.4.2.a). Les images
copiées pour être jointes à un message sont supprimées à un démarrage suivant, une heure au moins après.

## Ligne de commande

La ligne de commande suit les mêmes règles que la fenêtre (aucun réseau, mêmes fichiers temporaires).
Attention : votre terminal peut garder dans son propre historique les commandes tapées, donc le destinataire, le motif
et les noms de fichiers. Effacez-le si besoin.

## Les copies filigranées

Le filigrane fait partie de l'image : il ne s'enlève pas comme un calque. Les informations cachées du fichier
d'origine (position GPS d'une photo, appareil, auteur, titre) sont retirées. La copie ne porte ni le nom de l'éditeur
ni celui du logiciel. Son nom proposé reprend celui de l'original suivi de `_filigrane` : vous pouvez le changer au
moment d'enregistrer.

Un filigrane rend la réutilisation frauduleuse d'une copie plus difficile et plus visible ; il ne peut pas l'empêcher
dans tous les cas. Gardez vos originaux.

## Contactez-nous (Menu › Contactez-nous)

Philippine n'envoie rien lui-même : le message est préparé dans votre messagerie et c'est vous qui l'envoyez. Vous pouvez y joindre
un court relevé technique, sans aucune donnée personnelle : la version de Philippine et, par tranches, votre système (Windows 10, 11,
Linux, Mac), la mémoire vive, le nombre de cœurs, la largeur d'écran, la langue, le thème et le convertisseur Word. Il est écrit sous
forme d'un code court (par exemple `FG1-S2R4C3E3L1T2W1-V1.4.0`) et la fenêtre vous montre ce qu'il veut dire avant l'envoi. Un signalement
de bogue y joint un rapport lisible, affiché dans la fenêtre (versions, système, polices, thème,
sans contenu personnel). Un signalement de bogue peut s'en passer ; un avis ne peut pas être envoyé sans lui, pour que nous puissions l'interpréter. Ce que vous saisissez
est transmis à l'éditeur pour traiter votre retour, et pour cela seulement. Si vous saisissez votre adresse, elle est écrite **en clair** dans le message ; si vous joignez les informations
techniques, une copie chiffrée suit aussi le code. La fenêtre vous le dit avant l'envoi. Philippine ne
lit jamais d'adresse ailleurs que dans ce champ (ni compte Windows, ni messagerie).

## Contact

Anthony BELKACEM EI, 200 rue de la Croix Nivert, 75015 Paris. Questions : apps@ohtna.fr
