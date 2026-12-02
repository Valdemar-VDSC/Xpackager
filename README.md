![XPackager — installateurs macOS signés et notarisés](assets/banner-fr.png)

*[English version: [README.en.md](README.en.md)]*

# XPackager

Fabrique des **installateurs macOS** — des `.pkg` signés, notarisés et agrafés — à partir
d'un projet que l'on règle dans une interface, sans écrire une ligne de `pkgbuild` ni de
`productbuild`.

Cible **macOS 15** et au-delà. Gratuit — [soutenu par vos dons](#soutenir).

Ce dépôt porte la **documentation** et les **versions distribuées**. Le source de
l'application n'y figure pas.

---

## Télécharger

Tout est dans la [dernière version](../../releases/latest) :

| Fichier | Ce que c'est |
|---|---|
| `XPackager-x.y.z.pkg` | L'application et, en option, son outil en ligne de commande |

Le paquet s'installe d'un double-clic. Il est lui-même fabriqué par XPackager, signé et
notarisé — c'est sa propre démonstration.

## Ce qu'il fait

- **Le contenu à installer** se compose par glisser-déposer depuis le Finder : une `.app`,
  un dossier avec son arborescence, un outil en ligne de commande. Permissions, propriétaire
  et groupe ajustables par élément.
- **Plusieurs composants** donnent une installation personnalisée, avec ses cases à cocher,
  ses choix présélectionnés et ses scripts d'avant et d'après installation. Un composant peut
  être un **groupe** qui réunit les autres sous une seule case, sur plusieurs niveaux, et
  nommer les **applications à quitter** avant que l'installation ne commence.
- **Les prérequis** bloquent l'installation hors de leur domaine : version minimale de
  macOS, architectures autorisées, présence d'un fichier, mémoire disponible, installation
  réservée au volume de démarrage.
- **Les quatre écrans de l'installateur** — Bienvenue, Lisez-moi, Licence, Conclusion — se
  rédigent dans un éditeur riche, ou s'importent depuis un `.rtf` existant. Image de fond
  comprise.
- **Un installateur multilingue** se décrit dans le même projet : chaque écran, le titre et
  les intitulés de choix se traduisent langue par langue, avec une langue de référence qui
  sert de secours et un indicateur d'avancement des traductions.
- **La signature et la notarisation** se font dans la foulée de la construction. Le contenu
  est re-signé en Hardened Runtime sur une copie — les originaux ne sont pas touchés — puis
  le paquet part chez Apple et revient avec son ticket agrafé.
- **Un outil en ligne de commande**, `xpackagerbuild`, construit le même paquet à partir du
  même fichier de projet, pour un script de livraison ou une intégration continue.
- **Les paquets sont compressés** avec l'algorithme le plus récent dès qu'une version
  minimale de macOS est déclarée : environ un tiers de poids en moins.
- **Un script de désinstallation** se génère depuis les reçus que macOS tient à jour. Il
  enlève ce que le paquet a posé, et seulement cela : les dossiers partagés restent.
- **Les mises à jour** se cherchent depuis le menu de l'application. Le paquet téléchargé
  est mis en quarantaine, comme le ferait un navigateur, puis vérifié — signature,
  notarisation, éditeur — avant d'être remis à l'installateur.

## Premiers pas

Le [guide](GUIDE.md) part de zéro : l'application vient d'être téléchargée et n'a jamais été
ouverte. Il couvre la feuille de vérification du premier démarrage, l'obtention des
certificats chez Apple — la partie longue, et celle où l'on se trompe le plus —,
l'enregistrement d'un profil de notarisation, puis un exemple complet jusqu'au paquet
vérifié.

## Soutenir

XPackager est **gratuit**, et le reste : rien n'est verrouillé, il n'y a pas de version
d'essai ni de fonction réservée. Un don encourage la suite si l'outil vous rend service —
10, 20 ou 50 €, ou le montant de votre choix.

[![Faire un don avec PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?hosted_button_id=J5GEC6T9ZX2XE)

Ou en scannant ce code :

<img src="assets/donate-qr.png" width="150" alt="Code QR de donation PayPal">

Le bouton se trouve aussi dans l'application : **À propos de XPackager**, et dans le menu
**Aide ▸ Faire un don…**

### Ce qu'un don vous donne

Une **licence à votre nom**, envoyée par courriel sous la forme d'un document
`.xpacklicence`. Un double-clic suffit : XPackager le reconnaît, l'enregistre et vous
remercie par votre nom. **Réglages ▸ Licence** en affiche l'état, et réinstalle au besoin
un document que vous auriez rangé ailleurs.

Elle n'ouvre aucune fonction, puisque aucune n'était fermée. Ce qu'elle change : votre nom
dans **À propos**, et le journal de construction qui n'ajoute plus sa ligne de rappel après
une construction réussie — le seul rappel de toute l'application.

## Avec quoi c'est fait

XPackager est écrit en **Xojo**, au-dessus de **[VDSTools](https://github.com/Valdemar-VDSC/VDSTools-dist)**
— chrome de fenêtre, barre latérale, barre d'outils et contrôles macOS natifs, en Xojo pur.

## Assistance

Une question, une anomalie : **support@vdsc.fr**, ou les
[tickets](../../issues) de ce dépôt.
