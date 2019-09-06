Welcome to the BlockChain_IMIE wiki!

# Projet NotarIO

## Livraison attendue
    • Travail à réaliser seul ou à 2
    • Manuel d'installation
    • Manuel de développement
    • Manuel d'utilisation
    • Tests unitaires
    • Smart contracts Ethereum de NotarIO avec Truffle en codant avec Solidity
    • Réaliser l'application décentralisée pour Ethereum avec le web3 de votre choix parmi JS, PHP, Python et Java
    • Option : Smart contracts Hyperledger Composer de NotarIO avec Playground


# Objectif

Certifier les documents administratifs dans les entreprises
Déroulement

## Enregistrement d'un nouveau document
   1. Le service RH de l'entreprise E et le salarié S rédige le contrat de travail au format numérique.
   2. Le service RH et le salarié S signent numériquement le document.
   3. Le service RH dépose le contrat de travail du salarié S dans la blockchain avec horodatage.
   4. Le manager M consulte le contrat de travail du salarié S au format document numérique.

## Enregistrement d'un smart contract représentant un contrat de travail
   1. Le service RH de l'entreprise E et le salarié S rédige le contrat de travail au format smart contract.
   2. Le service RH et le salarié S signent le smart contract.
   3. Le service RH ajoute le contrat de travail du salarié S au format smart contract dans la blockchain avec horodatage.
   4. Le manager M consulte le contrat de travail du salarié S au format smart contract.
   5. Le paiement du salaire du salarié S est réalisé par l'entreprise E en ether en fonction du smart contract représentant le contrat de travail qui lie le salarié S à l'entreprise E.

## Contraintes
### Types de documents administratifs
Les documents administratifs pris en charge par NotarIO sont : CDI, CDD, stage, justificatif de domicile (EDF, internet et eau), ainsi que la mutuelle. Il est recommandé d'utiliser le mécanisme d'héritage pour faciliter le développement.

## RGPD
Par respect du RGPD, il est obligatoire que les salariés puissent supprimer leurs données de la blockchain lorsqu'ils le désirent. Une solution est de crypter toutes les données concernant les salariés avec une clé privée propre au salarié. Seule la clé publique associée à cette clé privée peut déchiffrer le contenu appartenant au salarié. Avec cette méthode, il suffit de supprimer la paire de clés pour assurer au salarié que ses données ne pourront plus être accédées.
Stockage numérique
Les documents numériques ne doivent pas être stockés directement dans la blockchain. A la place, vous devez indiquer une valeur identifiant l'emplacement du fichier. Vous pouvez, par exemple, utiliser IPFS pour réaliser cette tâche. Il est vivement recommandé de crypter le document stocké sur IPFS avec un système de clé privée / clé publique à mettre en place entre l'émetteur et le destinataire du document.