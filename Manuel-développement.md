# Etape 1 
Nous avons réalisé une ébauche de schéma d'architecture.

![](https://media.discordapp.net/attachments/502398241506328577/616561487535800326/Capture2.PNG?width=602&height=613)

## Architecture 

- User
   - Manager
   - Employee
- Contract
   - Document
   - Smart_Contract
- Company

*** 
# Modification Contract
## Contract NotarIO

```
Contract NotarIO{
   struct Company{
        string name;
        string  siren;
        address  address_company;
        address  company_address ;
    }
   struct employee{
        string name ;
        address payable address_employee ;
    }

}
```

## Heritage du contract
### Document_NotarIO (Utilisation IPFS)
```
Contract Document_NotarIO is NotarIO{
    string  ipfsHash  ;        // IPFS hash
    string title;           // title
    uint256 uploadedOn;     // Uploaded timestamp
    string path_miniature;  // Path du chemin des miniatures
}
```

### Smart_NotarIO (Contrat de travail + Payement du salaire)
```
contract Smart_NotarIO is NotarIO{
    struct CDD {
        uint StartedDate;
        uint EndedDate;
        uint salary ;
    }
}
```
