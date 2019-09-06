# Installation du projet NotarIO

## Install Truffle 

`npm install -g truffle`
> Download the box. This also takes care of installing the necessary dependencies.

## Install du template projet Pet-Shop
`truffle unbox pet-shop`
> Run the development console.

``truffle develop``
> Compile and migrate the smart contracts.

`compile`
`migrate`

Run the liteserver development server (outside the development console) for front-end hot reloading. Smart contract changes must be manually recompiled and migrated.

*** 
# Modification du Template afin qu'il réponde aux besoins du projet NotarIO

## Clone du projet Github
> git clone https://github.com/pierre56/BlockChain_IMIE.git

## Install de l'IPFS
Voir la page [ WIKI IPFS](https://github.com/pierre56/BlockChain_IMIE/wiki/IPFS)

## Lancement de l'environnement de developpement
> Serves the front-end on http://localhost:3000
`npm run dev`

## Lancement des test
> Truffle test