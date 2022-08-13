# Routes
/
>  Root Route Sends JSON Full Blockchain
```
GET
```
/snapshot
>  Creates a Backup for the blockchain
```
GET
```
/reload
>  Uploads the Backup to the blockchain
```
GET
```
/mine
>  Verifies blockchain and updates the blocks if needed
```
POST ~ Parameters (PUBLIC KEY)
```
/buyCur
>  Buys Currency and Adds it to a specific wallet
```
POST ~ Parameters (PUBLIC KEY, CURRENCY ABBREVIATION, AMOUNT OF TOKENS)
```

/sellCur
>  Sell Currency and Subtracts it to a specific wallet
```
POST ~ Parameters (PUBLIC KEY, CURRENCY ABBREVIATION, AMOUNT OF TOKENS)
```
/send
>  Send Currency From Person to person
```
POST ~ Parameters (RECIPIENT PUBLICKEY, SENDER PUBLICKEY, AMOUNT OF TOKENS, CURRENCY ABBREVIATION)
```
/createCurrency
>  Creates Currency and SubBlockchain for transactions
```
POST ~ Parameters (NAME OF CUR, AMOUNT OF TOKENS, CURRENCY ABBREVIATION, LIQUIDITY, OWNER PUBLICKEY) 
```
/addBalance
>  Allows You to Add Balance to an Account for Testing or use
```
POST ~ Parameters (PUBLIC KEY, AMOUNT)
```
/newTrans
>  Creates Transaction for Specific Chain or Subchain
```
POST ~ Parameters (DATA, PUBLIC KEY, AMOUNT OF TOKENS, CURRENCY ABV)
```
/newVote
>  Creates a Poll to Vote
```
POST ~ Parameters (POLL QUESTION)
```
/vote
>  Add Vote to Poll
```
POST ~ Parameters (HASH, VOTE) VOTE (0 = No, 1 = Yes)
```
/createContract
>  Creates a Contract Between two people with a  set cost
```
POST ~ Parameters (DATA, CONTRACT CREATOR, CONTRACTEE, COST, DAYS IN EFFECT)
```
/sendIn
>  Sends Minecraft Items to be stored on the blockchain
```
POST ~ Parameters (INVENTORY ITEMS, PLAYERS UUID)
```
/recIn
>  Gets items from the blockchain
```
POST ~ Parameters (PLAYERS UUID)
```
/createWallet
>  Creates a Wallet Connected with the UUID of the Minecraft User
```
POST ~ Parameters (UUID)
```