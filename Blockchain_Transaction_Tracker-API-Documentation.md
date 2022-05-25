# Blockchain_Transaction_Tracker API
Blockchain_Transaction_Tracker API can be used to query information about the history of ethereum tranansactions and ERC20 token transactions, wallet info, and statistics. There is no warranty for provided data.

> You can use this API for free, but you have to place references to the Blockchain_Transaction_Tracker API on your website. Alternatively, you can use Blockchain_Transaction_Tracker API's direct links to ethereum and ERC20 Token transactions.

## API Key Limits
You can use etherscan.io API key for free. See fair usage limits below:

    Requests are limited to 5 calls per second.
    Max number of API calls: 100,000/day.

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
* [getLatestEtherPrice](#get-latest-ether-price)
* [postEthSupplyCount](#post-eth-supply-count)
* [getGasPriceStats](#get-gas-price-stats)
* [getTransactionInfo](#get-transaction-info)
* [postTransactionInfo](#post-transaction-info)
* [postETHTxInfoWithAddress](#post-ETHTxInfo-with-address)
* [postTokenTxInfoWithAddress](#post-TokenTxInfo-with-address)
* [postEthAccountTraceRecord](#post-eth-account-trace-record)
* [postERC20TokenAccountTraceRecord](#post-ERC20Token-account-trace-record)
* [postWalletTraceRecord](#post-wallet-trace-record)
* [postTxlistChainWithAddress](#post-TxlistChain-with-address)
* [getEtherBalance](#get-ether-balance)
* [getTokenBalanceList](#get-token-balance-list)
* [postTokenTxChainWithAddress](#post-TokenTxChain-with-address)
* [postBlockInfo](#post-block-info)   

You can find the detailed information about above APIs through the following link:   
[Blockchain_Transaction_Tracker_API_Doc](https://documenter.getpostman.com/view/19186031/Uz59NeXp)
