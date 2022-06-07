# Blockchain_Transaction_Tracker API
Blockchain_Transaction_Tracker API can be used to query information about the history of ethereum tranansactions and ERC20 token transactions, wallet info, and statistics. There is no warranty for provided data.

> You can use this API for free, but you have to place references to the Blockchain_Transaction_Tracker API on your website. Alternatively, you can use Blockchain_Transaction_Tracker API's direct links to ethereum and ERC20 Token transactions.

## API Key Limits
You can use etherscan.io API key for free. See fair usage limits below:

    Requests are limited to 5 calls per second.
    Max number of API calls: 100,000 calls per day.

## API Index
### Servers
Blockchain_Transaction_Tracker can search for Ethereum or ERC20 token transactions on Ethereum Mainnet, Ropsten Testnet, Kovan Testnet, Rinkeby Testnet, etc.
Network | Address
--------|--------
Ethereum Mainnet | https://etherscan.io/
Ropsten Testnet | https://ropsten.etherscan.io/
Kovan Testnet | https://kovan.etherscan.io/
Rinkeby Testnet | https://rinkeby.etherscan.io/

## API Methods Documentation
An API token must be provided in the .env file for all methods.
* [getLatestEtherPrice](https://documenter.getpostman.com/view/19186031/Uz59NeXp#6951c54e-37ea-4a27-aac3-551d2bbb02a8)
* [postEthSupplyCount](https://documenter.getpostman.com/view/19186031/Uz59NeXp#dcc12755-be77-4818-bee0-0390739b2568)
* [getGasPriceStats](https://documenter.getpostman.com/view/19186031/Uz59NeXp#3f5cc250-fa18-4364-a222-b20965f8830f)
* [getTransactionInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#3d358b74-1400-495d-bf8c-894b48220e58)
* [postTransactionInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#9dee2f0d-e05c-45eb-9a95-c9ae5df51bce)
* [postETHTxInfoWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#906d2797-f965-457b-8160-1fc0018eab08)
* [postTokenTxInfoWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#b74972f0-62a7-48ac-8aea-7d4584b874a9)
* [postEthAccountTraceRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#86223afa-a46a-487c-8cfe-b9c3006f487b)
* [postERC20TokenAccountTraceRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#e879e987-bb66-46c1-b542-1e1faa0b632a)
* [postWalletTraceRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#aab526fb-14dd-4940-8ee1-a98191b093bd)
* [postTxlistChainWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#89e98b64-d03d-48c8-9f34-37b5728dd8f5)
* [getEtherBalance](https://documenter.getpostman.com/view/19186031/Uz59NeXp#61ed9472-686b-4133-888c-9f7dbd7dfc01)
* [getTokenBalanceList](https://documenter.getpostman.com/view/19186031/Uz59NeXp#ad006c41-15cf-42dc-9ff4-cec0c758ddf8)
* [postTokenTxChainWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#5f62117a-f789-4e56-aae5-af33b0b04f3b)
* [postBlockInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#042800b7-cab1-4583-b9b6-753227b9ffd4)  
* [getLatestTransactions](https://documenter.getpostman.com/view/19186031/Uz59NeXp#8af3ba22-b804-43ef-a0dc-ac9ccdbb08f0)
* [getETHTransactionsInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#5ff43be4-5108-4007-9ce0-eb5d9820a00d)
* [getTokenTxInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#0eba01c0-c9ba-4088-a0cb-3c57a3ea0d36)
* [getTxChainFrom](https://documenter.getpostman.com/view/19186031/Uz59NeXp#a110061e-e9ff-44c1-ace8-e6588fc67f6f)
* [getTokentxChainFrom](https://documenter.getpostman.com/view/19186031/Uz59NeXp#faefd2a2-a1f1-4b25-8637-1bd062881ff4)
* [getEthAccountRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#bb4694d0-0d30-418c-8ffc-5ad4fa9d8fd1)
* [getERC20TokenAccountRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#b12bd276-49db-412a-9748-aa19f77d165f)
* [getWalletRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#b56e4fbe-a107-4963-a78b-8567ba2d16b7)
* [getTransactionsPerHour](https://documenter.getpostman.com/view/19186031/Uz59NeXp#501ea1f4-ea9f-4498-8779-ec0c55d1affa)
* [getEthSupplyCount](https://documenter.getpostman.com/view/19186031/Uz59NeXp#689ad524-d35d-4e17-9372-9a433f7d7c6b)  

***

### Get latest ether price

Returns the latest ethereum price based on etherscan.io

**Request & Response**

* [getLatestEtherPrice](https://documenter.getpostman.com/view/19186031/Uz59NeXp#6951c54e-37ea-4a27-aac3-551d2bbb02a8)   

### Post ethereum total supply

Stores the total supply of the ethereum

**Request & Response**

* [postEthSupplyCount](https://documenter.getpostman.com/view/19186031/Uz59NeXp#dcc12755-be77-4818-bee0-0390739b2568)

### Get statistics of gas price

Returns the high, medium, low value of gas price

**Request & Response**

* [getGasPriceStats](https://documenter.getpostman.com/view/19186031/Uz59NeXp#3f5cc250-fa18-4364-a222-b20965f8830f)

### Get the blockchain transaction information

Returns the transaction information of a specific wallet address

**Request & Response**

* [getTransactionInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#3d358b74-1400-495d-bf8c-894b48220e58)

### Post the blockchain transaction information

Stores the transaction information of a specific block

**Request & Response**

* [postTransactionInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#9dee2f0d-e05c-45eb-9a95-c9ae5df51bce)

### Post ethereum transaction information

Stores the ethereum transaction information of a specific wallet address

**Request & Response**

* [postETHTxInfoWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#906d2797-f965-457b-8160-1fc0018eab08)

### Post ERC20 token transaction information

Stores the ERC20 token transaction information of a specific wallet address

**Request & Response**

* [postTokenTxInfoWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#b74972f0-62a7-48ac-8aea-7d4584b874a9)

### Post ethereum account search history

Stores the ethereum account search record

**Request & Response**

* [postEthAccountTraceRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#86223afa-a46a-487c-8cfe-b9c3006f487b)

### Post ERC20 token account search history

Stores the ERC20 token account search record

**Request & Response**

* [postERC20TokenAccountTraceRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#e879e987-bb66-46c1-b542-1e1faa0b632a)

### Post wallet address search history

Stores the wallet address search record

**Request & Response**

* [postWalletTraceRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#aab526fb-14dd-4940-8ee1-a98191b093bd)

### Post ethereum transaction tracking results

Stores the ethereum transaction tracking results for a specific wallet address

**Request & Response**

* [postTxlistChainWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#89e98b64-d03d-48c8-9f34-37b5728dd8f5)

### Post ERC20 token transaction tracking results

Stores the ERC20 token transaction tracking results for a specific wallet address

**Request & Response**

* [postTokenTxChainWithAddress](https://documenter.getpostman.com/view/19186031/Uz59NeXp#5f62117a-f789-4e56-aae5-af33b0b04f3b)

### Get ethereum balance

Gets the ethereum balance of a specific wallet address

**Request & Response**

* [getEtherBalance](https://documenter.getpostman.com/view/19186031/Uz59NeXp#61ed9472-686b-4133-888c-9f7dbd7dfc01)

### Get ERC20 token balance list

Gets the ERC20 token balance list of a specific wallet address

**Request & Response**

* [getTokenBalanceList](https://documenter.getpostman.com/view/19186031/Uz59NeXp#ad006c41-15cf-42dc-9ff4-cec0c758ddf8)

### Post the latest block information

Stores the latest block information based on etherscan.io

**Request & Response**

* [postBlockInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#042800b7-cab1-4583-b9b6-753227b9ffd4)

### Get latest transactions

Gets the latest transactions based on DB

**Request & Response**

* [getLatestTransactions](https://documenter.getpostman.com/view/19186031/Uz59NeXp#8af3ba22-b804-43ef-a0dc-ac9ccdbb08f0)

### Get the ethereum transaction information

Gets the ethereum transaction information from DB

**Request & Response**

* [getETHTransactionsInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#5ff43be4-5108-4007-9ce0-eb5d9820a00d)

### Get the ERC20 token transaction information

Gets the ERC20 token transaction information from DB

**Request & Response**

* [getTokenTxInfo](https://documenter.getpostman.com/view/19186031/Uz59NeXp#0eba01c0-c9ba-4088-a0cb-3c57a3ea0d36)

### Get ethereum transaction tracking results

Gets ethereum transaction tracking results of a specific wallet address from DB

**Request & Response**

* [getTxChainFrom](https://documenter.getpostman.com/view/19186031/Uz59NeXp#a110061e-e9ff-44c1-ace8-e6588fc67f6f)

### Get ERC20 token transaction tracking results

Gets ERC20 token transaction tracking results of a specific wallet address from DB

**Request & Response**

* [getTokentxChainFrom](https://documenter.getpostman.com/view/19186031/Uz59NeXp#faefd2a2-a1f1-4b25-8637-1bd062881ff4)

### Get ethereum account search record

Gets the ethereum account search record from DB

**Request & Response**

* [getEthAccountRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#bb4694d0-0d30-418c-8ffc-5ad4fa9d8fd1)

### Get ERC20 token account search record

Gets the ERC20 token account search record from DB

**Request & Response**

* [getERC20TokenAccountRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#b12bd276-49db-412a-9748-aa19f77d165f)

### Get wallet address search record

Gets the wallet address search record from DB

**Request & Response**

* [getWalletRecord](https://documenter.getpostman.com/view/19186031/Uz59NeXp#b56e4fbe-a107-4963-a78b-8567ba2d16b7)

### Get transaction count per hour

Gets the number of transactions per hour from DB

**Request & Response**

* [getTransactionsPerHour](https://documenter.getpostman.com/view/19186031/Uz59NeXp#501ea1f4-ea9f-4498-8779-ec0c55d1affa)

### Get total ethereum supplies

Gets the total number of ethereum supplies from DB

**Request & Response**

* [getEthSupplyCount](https://documenter.getpostman.com/view/19186031/Uz59NeXp#689ad524-d35d-4e17-9372-9a433f7d7c6b)

***

You can find the full detailed information about above APIs through the following link:   
[Blockchain_Transaction_Tracker_API_Doc](https://documenter.getpostman.com/view/19186031/Uz59NeXp)
