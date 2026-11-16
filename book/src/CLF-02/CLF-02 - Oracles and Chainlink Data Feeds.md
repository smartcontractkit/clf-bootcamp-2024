# CLF-02 \- Oracles and Chainlink Data Feeds

## Learning Objectives

LO1: Outline Oracles  
LO2: Use Chainlink Data Feeds

# Oracles

## Oracles Concepts

Blockchains are “sealed” systems. They are designed to be isolated and deterministic. In this context, deterministic means that identical inputs will _always_ produce identical outputs. This is achieved by the consensus mechanism–all the nodes in the blockchain must agree on the state of the data in each transaction.

For security and design reasons, blockchains cannot access external data on the public Internet directly. This has big benefits for the security and permanence of the data record, but comes with trade-offs and downsides\!

For instance, achieving synchronization and consensus across all the nodes in a tamper-resistant way causes a bit more latency than traditional computing services. Furthermore This isolation-by-design feature of blockchain significantly limits the functionality of smart contracts, as many applications \- from finance to insurance \- depend on real-time data from external sources such as market information or IoT devices.

Those constraints, often referred to as “[The Oracle Problem](https://chain.link/education-hub/oracle-problem)”, add friction to the adoption of blockchain technology, even for use cases where the benefits are huge.

Overcoming this external connectivity constraint requires an additional infrastructure component known as an oracle. Oracles solve the specific problem of connectivity between blockchains and other computing systems by providing a trusted way to bring off-chain data onto the blockchain, ultimately enabling smart contracts to securely and reliably execute based on real-world events and communicate with traditional systems.

As you now understand, Oracles are essential for expanding the functionality and real-world applicability of smart contracts, enabling them to interact with and react to events outside the blockchain in a secure and reliable manner.

### **The Role of a Blockchain Oracle**

Oracles can be thought of as an infrastructure “layer” in decentralized applications (dApps) that facilitate communication between onchain and offchain environments.

They perform several critical functions:

1. **Listening**: Detecting when a smart contract on a blockchain is requesting external data.  

2. **Extracting**: Fetching this data from off-chain sources.  

3. **Formatting**: Converting the data into a blockchain-compatible format.  

4. **Securing & Validating**: Ensuring the data's integrity through cryptographic proofs.  

5. **Computing**: Executing specific computations off-chain to augment data and/or to provide scalability, efficiency, and security to dApps.  

6. **Broadcasting**: Sending the verified data back to the blockchain. Since the data needs to be agreed on by all nodes in the blockchain, it is referred to as “broadcasting”.  

7. **Delivery**: Delivering computation results to external systems as needed, or from external systems back into smart contracts.

### **Types of Blockchain Oracles**

1. **Inbound Oracles**: These oracles bring external data to the blockchain. For example, they deliver information such as weather conditions, sports scores, or stock prices into a smart contract.

2. **Outbound Oracles**: These oracles send data from the blockchain to external systems. They enable smart contracts to communicate and interact with computer systems in the outside (off-chain) world.

3. **Consensus Oracles**: These oracles aggregate data from multiple sources and provide a single source of truth to the smart contract. This is done to improve the reliability and accuracy of the data.

4. **Cross-Chain Oracles**: These oracles facilitate communication and data exchange between different blockchain networks (each of which is like an isolated “island”). Cross-Chain Oracles are essential for interoperability between different blockchains.

### Centralized vs. Decentralized Oracles

Centralized oracles are where the oracle service or infrastructure exists as a single node. As you can imagine, centralized oracles introduce a single point of failure. If that central oracle node shuts down, the blockchain gets cut-off from external data.

Centralized oracles are also easier targets for attacks—for the same reason as above\! Furthermore, the risk of a centralized oracle getting “compromised” or manipulated is higher than a decentralized oracle, which destroys the reliability of the data it supplies.

Decentralized oracles avoid single points of failure and reduce the risk of manipulation by distributing the oracle service across multiple nodes to improve security.

### When to Use Oracles

**Data Exchange:** Oracles enable smart contracts to interact with global data sources, making them far more versatile and useful across different applications.

**Automation:** By using oracles, smart contracts can automate processes that depend on external data, such as triggering payments or executing trades based on market prices. These automation oracles can also remove the need for dependence on humans or centralized entities to trigger the operation of a smart contract when specific conditions are met.

## Chainlink Oracles Overview

Chainlink is a network of decentralized oracle networks that provide reliable, tamper-proof inputs and outputs for complex smart contracts on any blockchain. It was created to solve the "oracle problem," which refers to the challenge of getting reliable off-chain data into a blockchain in a secure, reliable, scalable, and decentralized manner.

It employs a combination of:

- Open-source technology for transparency and community engagement.
- Decentralization at both node and data levels to avoid single points of failure.
- Data signing to verify data integrity and ensure quality.
- Monitoring systems to assess and enhance node reliability.

By leveraging these techniques, Chainlink enables smart contracts to securely and scalably interact with (and rely on) external data.

The decentralized nodes mitigate against single points of failure associated with centralized oracles. The use of multiple oracle nodes and data sources helps mitigate the risk of inaccurate data being fed into smart contracts.

Chainlink has become a crucial part of the decentralized finance ([DeFi)](https://chain.link/use-cases/defi) ecosystem, with partnerships and integrations across a wide array of blockchains and protocols. Its growing network of data providers and consumers has made it one of the most widely adopted oracle solutions in the blockchain space.

Chainlink continues to expand its capabilities, aiming to provide the infrastructure necessary for a truly decentralized and verifiable web, where smart contracts can interact with the real world in a secure and trustless manner.

# Chainlink Data Feeds

In this section we will learn about Chainlink Data Feeds.

Here are some reference resources on Data feeds:

- [Using Data Feeds | Chainlink Documentation](https://docs.chain.link/docs/using-chainlink-reference-contracts)
- [Developer Hub | Data](https://dev.chain.link/products/data)

## Chainlink Data Feeds Fundamentals

Chainlink Data Feeds allow you to fetch real-world data such as asset prices, reserve balances, and L2 sequencer health and use that data in your smart contract.

Data feeds provide many different types of data for your applications, such as:

- [Price Feeds](https://docs.chain.link/data-feeds#price-feeds)
- [Proof of Reserve Feeds](https://docs.chain.link/data-feeds#proof-of-reserve-feeds)
- [Rate and Volatility Feeds](https://docs.chain.link/data-feeds#rate-and-volatility-feeds)
- [L2 Sequencer Uptime Feeds](https://docs.chain.link/data-feeds#l2-sequencer-uptime-feeds)

You will learn more about these in due course, so don’t feel the need to understand them fully now.

### Data Feed Components

Data Feeds include the following components:

- **Consumer:** A consumer is an onchain or offchain application that uses (i.e., consumes) Data Feeds. Onchain Consumer smart contracts use Chainlink’s [AggregatorV3Interface](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.8/shared/interfaces/AggregatorV3Interface.sol) to interact with the Chainlink Data Feed onchain contracts, and retrieve information from the smart contract that’s aggregating the relevant data. For a complete list of functions exposed in the AggregatorV3Interface, see the [Data Feeds API Reference](https://docs.chain.link/data-feeds/api-reference/#aggregatorv3interface).

- **Proxy Contract:** Proxy contracts are onchain smart contracts provided by Chainlink that act like proxy servers do in the traditional web world. Proxy contracts “point” to the correct aggregator contract that received data for a particular Data Feed. Using proxies enables the underlying aggregator to be upgraded without any service interruption to consuming contracts. The proxy will simply point to the new contract, and nothing changes for the consuming contract. The [EACAggregatorProxy.sol contract](https://github.com/smartcontractkit/chainlink/blob/contracts-v1.0.0/contracts/src/v0.6/EACAggregatorProxy.sol) on Github is a common example.

- **Aggregator Contract:** An aggregator is a smart contract managed by Chainlink that receives periodic data updates from the Chainlink decentralized oracle network. Aggregators store aggregated data onchain so that consumers can retrieve it and act upon it within the same transaction. It also that makes the data transparent and publicly verifiable. For a complete list of functions and variables available on most aggregator contracts, see the [Data Feeds API Reference](https://docs.chain.link/data-feeds/api-reference/#accesscontrolledoffchainaggregator).

### Chainlink Price Feeds

Chainlink Price Feeds are a specific type of decentralized data feed provided by the Chainlink network, designed to deliver reliable, tamper-proof price data for assets such as cryptocurrencies, commodities, and other financial instruments.

Price Feeds empower smart contracts to act on important, real-time data such as asset prices and market data. This is especially true in [DeFi](https://chain.link/use-cases/defi) applications, where accurate and timely pricing information is critical to providing a trust-minimized and efficient alternative to traditional finance.

### Common Use Cases

**DeFi Protocols**: Chainlink Price Feeds are used by various DeFi platforms like Aave and Compound to determine real-time asset prices for lending, borrowing, trading, and other financial services. For example, lending and borrowing platform [AAVE](https://aave.com/) uses Data Feeds to help ensure loans are issued at fair market prices and that loans are sufficiently collateralized at all times.

**Stablecoins**: Price Feeds help maintain the peg of stablecoins by providing accurate market values of assets used to “back” the stablecoin.

**Derivatives and Prediction Markets**: Chainlink Price Feeds are used to settle derivatives contracts and to provide real-time market data for prediction markets—you will learn more about these later.

## Find Available Chainlink Data Feeds

Asset prices are presented in asset pairs, as the value of one asset is expressed in relation to another (e.g., 1 USD is worth 0.89 Euro, and so on). You can get the pairs and chains where Data Feeds are available at [https://data.chain.link/](https://data.chain.link/). Note that Data Feeds are similar but not the same as Data *S*treams. Data Streams are covered later on in this course.

![](img/02/image1.png)

In order to get information from a Data Feed, you must know the feed’s onchain address. In the links below provide the addresses for Data Feeds across supported blockchain networks:

Chainlink Data Feeds Contract Addresses:  
[Price Feed Contract Addresses | Chainlink Documentation](https://docs.chain.link/docs/reference-contracts)

Data Feed Contract Addresses From the Sepolia Test Network:  
[Price Feed Contract Addresses | Chainlink Documentation](https://docs.chain.link/data-feeds/price-feeds/addresses?network=ethereum&page=1#sepolia-testnet)

## Building the Token Shop: A Smart Contract to Sell Tokens Using Chainlink Data Feeds to Calculate the Price

In this exercise, we will create a “TokenShop” smart contract using the Solidity programming language, which is designed for Ethereum-based blockchains.

This smart contract creates its own onchain token that others can buy from the smart contract.

First, open your remix IDE in a new tab by going to [https://remix.ethereum.org](https://remix.ethereum.org).

Click on the **File** **Explorer** button on the left vertical navigation bar and create a new file that you can name **TokenShop.sol**.  
![](img/02/image2.png)  
![](img/02/image3.png)

Copy the code below and paste it into your new TokenShop.sol file in Remix. If you have trouble copying the code, open [this github file](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/TokenShop.sol) in a new tab and copy the code from there.

When pasting into Remix, you may get an alert that you’re pasting code—just click **OK**.

```javascript
// SPDX-License-Identifier: MIT
pragma solidity 0.8.19;

// Deploy this contract on Sepolia

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";

interface TokenInterface {
    function mint(address account, uint256 amount) external;
}

contract TokenShop {

	AggregatorV3Interface internal priceFeed;
	TokenInterface public minter;
	uint256 public tokenPrice = 200; //1 token = 2.00 usd, with 2 decimal places
	address public owner;

	constructor(address tokenAddress) {
    	minter = TokenInterface(tokenAddress);
        /**
        * Network: Sepolia
        * Aggregator: ETH/USD
        * Address: 0x694AA1769357215DE4FAC081bf1f309aDC325306
        */
        priceFeed = AggregatorV3Interface(0x694AA1769357215DE4FAC081bf1f309aDC325306);
        owner = msg.sender;
	}

	/**
 	* Returns the latest answer
 	*/
	function getChainlinkDataFeedLatestAnswer() public view returns (int) {
    	(
        	/*uint80 roundID*/,
        	int price,
        	/*uint startedAt*/,
        	/*uint timeStamp*/,
        	/*uint80 answeredInRound*/
    	) = priceFeed.latestRoundData();
    	return price;
	}

	function tokenAmount(uint256 amountETH) public view returns (uint256) {
    	//Sent amountETH, how many usd I have
    	uint256 ethUsd = uint256(getChainlinkDataFeedLatestAnswer());		//with 8 decimal places
    	uint256 amountUSD = amountETH * ethUsd / 10**18; //ETH = 18 decimal places
    	uint256 amountToken = amountUSD / tokenPrice / 10**(8/2);  //8 decimal places from ETHUSD / 2 decimal places from token
    	return amountToken;
	}

	receive() external payable {
    	uint256 amountToken = tokenAmount(msg.value);
    	minter.mint(msg.sender, amountToken);
	}

    modifier onlyOwner() {
        require(msg.sender == owner);
        _;
    }

    function withdraw() external onlyOwner {
        payable(owner).transfer(address(this).balance);
    }
}
```

### Deploying TokenShop.sol

Go to the **Deploy & Run Transactions** tab within the Remix IDE. You want to make sure of two things:

1. That you’ve selected the TokenShop.sol Contract (not the TokenInterface called TokenShop.sol) from the contract field in the deployment tab. You will receive an error if you choose the TokenShop's Interface file.
2. That your MetaMask browser wallet is connected to the Sepolia testnet and also that you’ve connected to MetaMask as your Remix environment (the injected provider).

![](img/02/image4.png)

After it's deployed to Sepolia and you see the transaction details in Remix's console sub-window, copy your Token.sol Contract address from the Deployed Contracts UI in Remix

![](img/02/image5.png)

Make a note of this address and keep it in a text file that you can easily access. You will now need the address of the Token.sol contract you deployed in the last module. If you don’t have that address, you will need to repeat the steps we covered in the previous module about how to deploy the ERC20 token.

The TokenShop contract requires a TOKENADDRESS as an input parameter. So paste the Token.sol Contract address that you deployed in the previous module as the TOKENADDRESS input parameter.

![](img/02/image6.png)

Click on **Transact**, and this should open your MetaMask wallet window. Hit **Confirm** to initiate the transaction on Sepolia—this will deploy TokenShop.sol to the Sepolia network.

It’s a good idea to “pin” the TokenShop contract in this workspace so you can easily “reload” it if you end up closing Remix and returning later. Ideally, at this point, both your Token and your TokenShop contracts should be pinned to your active Remix Workspace.

Now lets give your TokenShop contract the approval it needs to be able to “mint” your tokens from the Token.sol contract\!

In the deployed contracts section, find your Token.Sol contract dropdown. Look for the **MINTER_ROLE** property button.

![](img/02/image7.png)

Click it to read the data from your smart contract. It should be “0x9f2df0fed2c77648de5860a4cc508cd0818c85b8b8a1ab4ceeef8d981c8956a6”

This is the [keccak256 hash](https://en.wikipedia.org/wiki/SHA-3) string representing the word “MINTER_ROLE”.

Next, paste that MINTER_ROLE hash string “0x9f2df0fed2c77648de5860a4cc508cd0818c85b8b8a1ab4ceeef8d981c8956a6” into the `grantRole() function` along with the address of the TokenShop contract you just deployed:  
![](img/02/image8.png)

Doing this will authorize your TokenShop to mint your newly created token.

Before we go on, let’s double-check and confirm that your TokenShop has indeed been authorized.

In your Token.sol Remix Dropdown menu, find the `hasRole` function. Expand the function and note that it requires two parameters: “role” and “account”. This function will tell us what role a given account has—in our case the account we are checking the role for the TokenShop contract address. By passing in these two pieces of data, the contract will return a boolean (true or false) indicating whether that address has that particular role assigned to it.

We are interested in the MINTER ROLE represented by “0x9f2df0fed2c77648de5860a4cc508cd0818c85b8b8a1ab4ceeef8d981c8956a6”, which you recently used.

Put in those two inputs and click on the **hasRole** button—it should return a boolean response of “true”.  
![](img/02/image9.png)

### Getting Price Data From Chainlink Price Feeds

Now we are going to use the Chainlink USD/ETH Price Feed that we referenced inside our TokenShop Contract.

Go to your TokenShop.sol deployed contract dropdown and find the `getChainlinkDataFeedLatestAnswer()` function. You can hover your mouse over the buttons to see the full function name. Click on the button to run the code inside that function on the blockchain. It will return a large integer—larger than you’d expect. This is because the Solidity language does not support decimal points, and this. in its own way, increases precision.

![](img/02/image10.png)  
This large number is the price of 1 ETH in terms of USD. But it needs decimals. Different feeds may have different decimal points.

You can find this data in the [Price Feeds Documentation](https://docs.chain.link/data-feeds/price-feeds/addresses?network=ethereum&page=1#sepolia-testnet) (make sure "Show More Details" is checked).

The integer we got back needs to be divided by 10 raised to the power of the number of decimal points.

Since the ETH/USD price feed's data has 8 decimal places, we can see that the price as per the screenshot is $3125.42553378 (divide the returned value by 10^8 to add the decimals back in).

### Buying Tokens From TokenShop

Open your Metamask and send 0.01 ETH to your TokenShop.sol Address. You will need to proceed through the two screens below to confirm the token your sending, in what quantity, and to which address (Tokenshop, in this case). This will send 0.01 Eth to your TokenShop contract and trigger the receive() function in it. Note that inside the receive() function there is a call to `minter.mint(),` which will mint a token from your Token.sol to your wallet address.  
![](img/02/image11.png)

![](img/02/image12.png)

In a few moments, once MetaMask confirms the transaction on the blockchain, you can check whether your freshly minted token shows in your account in two ways:

1. You can check your MetaMask wallet, under Tokens, to see if the Token you’ve previously added to your MetaMask has an updated balance.![](img/02/image13.png)
2. Or, you can switch to your Token.sol contract in Remix. Then, check how much of your Token is held by your wallet address by putting the wallet address in the `balanceOf()` function.

![](img/02/image14.png)

Congratulations\! You just bought your own freshly minted token that you deployed to the Sepolia blockchain\!
