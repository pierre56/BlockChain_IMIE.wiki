# IPFS
## Qu'est-ce que IPFS ?
IPFS est un protocole qui définit un système de fichiers adressable par le contenu.

## IPFS est un système de fichiers.
Il y a des répertoires et des fichiers montables sur votre système de fichiers.

## IPFS est un réseaux. 
Les fichiers sont accessibles via des passerelles comme https://ipfs.io. Les navigateurs peuvent être équipés d'extension pour utiliser le format ipfs:// directement, et adresser des signatures pour garantir l'authenticité du contenu.

## IPFS est réseaux p2p. 
Il prend en charge les transferts de fichiers peer-to-peer avec une architecture décentralisée et sans point de défaillance central.

## IPFS est CDN. 
Ajoutez un fichier à votre référentiel local. Il est désormais disponible dans le monde entier avec un adressage par hachage de contenu pour le cache et une distribution de bande passante de type BitTorrent.

## DOC
https://ipfs.io/#implementations
https://js.ipfs.io/
https://github.com/ipfs/js-ipfs

## examples
https://github.com/ipfs/js-ipfs/tree/master/examples

***
ToDo :
- [x] Installation de IPFS en local sur le poste (Via IPFS Desktop)
- [x] Installation de l'extension IPFS Compagnon sur Brave
- [ ] Utilisation de l'extension MetaMask afin d'intéragir avec la blockchain en local
   - Voir si possible de Pin un Noeud IPFS avec le compte MetaMask



***
# Choix IPFS ou en local
## utilisation d'un service en ligne
  https://globalupload.io/
  Min
  https://file.globalupload.io/zDRTqBgoJs.docx
  Hash
  https://ipfs.globalupload.io/QmXBr1pvNrSeFWX8UqhnpQn3BHt9yPncq3FXFd7q5uVZZc


## Installation de IPFS en local sur le poste
### [Doc](https://www.npmjs.com/package/ipfs)

 npm install ipfs --global

### PB rencontrés
#### Log
`
MSBUILD : error MSB3428: Impossible de charger le composant Visual C++ "VCBuild.exe". Pour corriger le problème, vous devez 1) installer le Kit de développement .NET Framew ork 2.0 SDK, 2) installer Microsoft Visual Studio 2005 ou 3) ajouter l'emplacement du composant au chemin d'accès système, s'il est installé ailleurs.  [C:\Users\pierre le
dorze\AppData\Roaming\npm\node_modules\ipfs\node_modules\tiny-secp256k1\build\binding.sln]
`
![bug_install_ipfs](https://github.com/pierre56/BlockChain_IMIE/blob/master/Documentation/IPFS/bug_install_ipfs.PNG)
### a faire
> Open CMD as admin
> très con il installe python 2.7 en mm temps -__-
npm install --global --production windows-build-tools


npm install node-gyp

## Install de IPFS Desktop
> Finalement très chiant avec npm
![IPFS_Desktop](https://github.com/pierre56/BlockChain_IMIE/blob/master/Documentation/IPFS/IPFS_Desktop.PNG)
https://github.com/ipfs-shipyard/ipfs-desktop#ipfs-desktop


## Run IPFS
> Auto avec IPFS Desktop
Localhost : 

***
## Installation de l'extension IPFS Compagnon sur Brave
https://chrome.google.com/webstore/detail/ipfs-companion/nibjojkomfdiaoajekhjakgkdhaomnch
![Brave_Localhost](https://github.com/pierre56/BlockChain_IMIE/blob/master/Documentation/IPFS/Brave_Localhost.PNG)

***
## Voir si possible de Pin un Noeud IPFS avec le compte MetaMask

https://docs.ipfs.io/guides/concepts/pinning/

***
## Ajout d'un fichier sur Noeud IPFS
![Push_file_notario](https://github.com/pierre56/BlockChain_IMIE/blob/master/Documentation/IPFS/Push_file_notario.PNG)

***
## Signature des documents avant dépose sur IPFS
### Signature des documents (Clef publique / clef privée)
https://solidity.readthedocs.io/en/v0.5.10/solidity-by-example.html

_________


