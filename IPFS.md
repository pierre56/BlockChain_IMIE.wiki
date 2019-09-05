# IPFS
## Qu'est-ce que IPFS ?
IPFS est un protocole qui définit un système de fichiers adressable par le contenu, coordonne la réception du contenu en combinant plusieurs idées comme Kadamélia, BitTorrent, Git et bien plus.

## IPFS est un système de fichiers.
Il y a des répertoires et des fichiers montables sur votre système de fichiers via à FUSE.

## IPFS est un réseaux. 
Les fichiers sont accessibles via des passerelles comme https://ipfs.io. Les navigateurs peuvent être équipés d'extension pour utiliser le format ipfs:// directement, et adresser des signatures pour garantir l'authenticité du contenu.

## IPFS est réseaux p2p. 
Il prend en charge les transferts de fichiers peer-to-peer dans le monde entier avec une architecture complètement décentralisée et sans point de défaillance central.

## IPFS est CDN. 
Ajoutez un fichier à votre référentiel local. Il est désormais disponible dans le monde entier avec un adressage par hachage de contenu convivial pour le cache et une distribution de bande passante de type BitTorrent.

## DOC
https://ipfs.io/#implementations
https://js.ipfs.io/
https://github.com/ipfs/js-ipfs

## examples
https://github.com/ipfs/js-ipfs/tree/master/examples

***
ToDo :
- [ ] Installation de IPFS en local sur le poste (Via IPFS Desktop)
- [ ] Installation de l'extension IPFS Compagnon sur Brave
- [ ] Utilisation de l'extension MetaMask afin d'intéragir avec la blockchain en local
   - Voir si possible de Pin un Noeud IPFS avec le compte MetaMask



***

## Installation de IPFS en local sur le poste
### [Doc](https://www.npmjs.com/package/ipfs)

 npm install ipfs --global

### PB rencontrés
#### Log
`
MSBUILD : error MSB3428: Impossible de charger le composant Visual C++ "VCBuild.exe". Pour corriger le problème, vous devez 1) installer le Kit de développement .NET Framew ork 2.0 SDK, 2) installer Microsoft Visual Studio 2005 ou 3) ajouter l'emplacement du composant au chemin d'accès système, s'il est installé ailleurs.  [C:\Users\pierre le
dorze\AppData\Roaming\npm\node_modules\ipfs\node_modules\tiny-secp256k1\build\binding.sln]
`
### a faire
> Open CMD as admin
> très con il installe python 2.7 en mm temps -__-
npm install --global --production windows-build-tools


npm install node-gyp

## Install de IPFS Desktop
> Finalement très chiant avec npm

https://github.com/ipfs-shipyard/ipfs-desktop#ipfs-desktop


## Run IPFS
> Auto avec IPFS Desktop
Localhost : 

***
## Installation de l'extension IPFS Compagnon sur Brave
https://chrome.google.com/webstore/detail/ipfs-companion/nibjojkomfdiaoajekhjakgkdhaomnch


***
## Voir si possible de Pin un Noeud IPFS avec le compte MetaMask

https://docs.ipfs.io/guides/concepts/pinning/
