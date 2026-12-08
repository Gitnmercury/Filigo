<p align="center"><img src="captures/icone.png" width="96" height="96" alt="La chouette de Philippine"></p>

<h1 align="center">Philippine</h1>

<p align="center"><b>Philippine, la marque fine.</b><br>Marquez vos justificatifs avant de les envoyer.</p>

Fiche de paie, justificatif de domicile, pièce d'identité : une copie envoyée peut être réutilisée. Philippine écrit en
travers de chaque page **à qui** elle est remise, **pour quoi** et **quand**.

Gratuit. Sans compte, sans cloud, sans télémétrie. Windows 10 / 11 et Linux. En français et en anglais.

*English: Philippine, the fine mark. It writes the recipient, the purpose and the date across every page of your document copies before you send
them. Free, offline, for Windows and Linux; the interface follows your system language.*

![L'original, inchangé, et la copie à envoyer](captures/04-copie.png)

## Télécharger

Dans la **[dernière version](../../releases/latest)** :

| Système | Fichier | Installation |
|---|---|---|
| Windows 10 / 11 | `install_philippine.exe` | double-clic, sans droit administrateur |
| Debian 12+, Ubuntu 24.04+ (64 bits) | `philippine_1.6.0_amd64.deb` | `sudo apt install ./philippine_1.6.0_amd64.deb` |

L'empreinte SHA-256 de chaque fichier figure dans les notes de la version.

> **Windows peut afficher « Windows a protégé votre PC ».** L'installeur est signé avec un certificat auto-signé, que Windows
> ne reconnaît pas. Vérifiez l'empreinte (PowerShell : `Get-FileHash .\install_philippine.exe`) ; si elle correspond :
> « Informations complémentaires », puis « Exécuter quand même ».

## En trois gestes

**1. Ouvrez un document** : PDF, photo, Word (.docx), OpenDocument ou texte (Word et texte demandent Microsoft Word ou LibreOffice).
L'original n'est jamais modifié.

![Écran d'accueil](captures/01-accueil.png)

**2. Dites à qui et pourquoi.** L'aperçu montre le filigrane en direct ; la couleur et l'opacité se règlent à côté.

![Le filigrane sur un justificatif fictif](captures/02-filigrane.png)

**3. Enregistrez**, puis envoyez la copie, pas l'original.

## Aussi

- **Masquer ce qui n'est pas demandé** : les zones choisies sont pixellisées dans la copie. Vérifiez-les avant l'envoi.

![Une zone masquée](captures/03-masquage.png)

- Plusieurs documents à la fois, ou réunis en un seul PDF ; copie de l'image pour la coller dans un message.
- Informations cachées de l'original (position GPS, appareil, auteur, titre) retirées de la copie.
- Thème clair ou sombre, polices pensées pour la lisibilité (dont une pour la dyslexie), trois tailles de texte.
- Guide de survie numérique : qui prévenir en cas de vol de documents ou d'usurpation d'identité.
- [Ligne de commande](COMMANDE.md) et installation silencieuse (`install_philippine.exe --silent`, qui vaut acceptation de la licence).

| ![Le menu](captures/05-menu.png) | ![Le thème sombre](captures/06-theme-sombre.png) |
|---|---|

## Ses limites

Un filigrane rend la réutilisation d'une copie plus difficile et plus visible. Il ne l'empêche pas dans tous les cas :
gardez vos originaux et vérifiez qui vous demande vos documents. Les lecteurs d'écran ne sont pas encore bien pris en charge.

## Confidentialité

Vos documents ne sont envoyés nulle part. Une seule connexion possible, **sur votre clic** (Menu › Version) : lire sur
GitHub le numéro de la dernière version. Détails : [confidentialité](PRIVACY.md) · [privacy](PRIVACY.en.md).

## Licence

Gratuit. Les grandes entreprises (250 salariés ou plus, ou plus de 50 M€ de
chiffre d'affaires, groupe compris) demandent un accord avant de l'utiliser. Vente et redistribution interdites sans
accord écrit ; pour partager Philippine, partagez ce lien. Ce n'est pas un logiciel « open source ».
[Texte complet](LICENSE.md) · [English](LICENSE.en.md) · [composants tiers](THIRD-PARTY-NOTICES.md)

Anciens noms : Filigo, MarqueTaPage, « Filigrane mes documents ». L'installeur remplace l'ancienne version, réglages conservés.

---

Anthony BELKACEM EI · Questions : apps@ohtna.fr · Licences : licence@ohtna.fr
