# CLF-08 \- Chainlink Data Streams and Chainlink Proof of Reserve

## Learning Objectives

LO1: Introduce Chainlink Data Streams  
LO2: Introduce Chainlink Proof of Reserve

# Chainlink Data Streams

Chainlink Data Streams provides offchain, low-latency delivery of market data that is verified onchain. The result: Decentralized applications (dApps) get pull-based, (on-demand) access to high-frequency market data backed by decentralized, fault-tolerant, and transparent infrastructure. 

Chainlink Data Streams is built using a new pull-based (on-demand) oracle design that maintains trust-minimization using onchain verification. In contrast, push-based oracle systems “push” data updates onchain when certain price thresholds or update time periods have been met. This is how Chainlink Data Feeds work, for example.  

## Push vs. Pull-Based Oracles

![](img/08/image1.png)

Push and pull based systems satisfy different use cases. 

Push-based oracles provide regular updates onchain at intervals determined by the oracle protocol. 

While many applications benefit from push-based oracles and require data only after it has been verified onchain, many time-sensitive applications—such as derivatives exchanges—require access to data that is updated at a higher frequency and delivered with lower latency. 

Pull-based oracles deliver these benefits while still cryptographically signing the data to ensure its accuracy. Chainlink Data Streams operates as a pull-based oracle where you can retrieve the freshest data in a report offchain and use it onchain any time. Verifying the report onchain confirms that the data was agreed upon and signed by the DON. 

Additionally, pull-based oracles deliver data onchain more efficiently by retrieving and verifying the data only when the application needs it. For example, a decentralized exchange might retrieve a Data Streams report and verify the data onchain when a user executes a trade. A push-based oracle repeatedly delivers data onchain even when that data is not immediately required by users.

Remember, Data Streams is a different design and architecture from Data Feeds—both provide the same sort of data but with different features, benefits, and use cases\!

## Chainlink Data Streams Fundamentals

Chainlink Data Streams has the following core components:

1. **A Chainlink Decentralized Oracle Network (DON):** For Data Streams, the Chainlink DON operates similarly to the DONs that power Chainlink Data Feeds, but rather than directly delivering the data onchain, DONs sign and deliver reports to the Chainlink Data Streams Aggregation Network. This enables the Data Streams DON to deliver reports more frequently (often with with sub-second latency) for time-sensitive applications. Nodes in the DON retrieve data from many different data providers, reach a consensus about the median price of an asset, sign a report including that data, and deliver the report to the Data Streams Aggregation Network.

2. **The Chainlink Data Streams Aggregation Network:** The Data Streams Aggregation Network stores the signed reports and makes them available for retrieval. The network is highly available and resilient because it uses what's known as an “active-active multi-site deployment” architecture. This means that infrastructure is distributed across multiple geographical sites. In this setup, all sites are active simultaneously, meaning they can independently handle requests and respond to users. This simultaneous and parallel operation ensures high availability and robust fault tolerance. These reports can then be “pulled” by consumers of Data Streams in one of two ways:  
   1. Chainlink Automation may request reports on behalf of a dApp (known as Streams Trade) or   
   2. Reports may be requested directly via the API (known as Streams Direct).  
        
3. **The Chainlink Verifier Contract:** This smart contract verifies the signature from the DON, cryptographically guaranteeing that the report has not been altered from the time that the DON signed the data and the point where a dApp pulls the data into the application.


## Available Chainlink Data Streams
   
Chainlink Data Streams primarily provide market pricing data for assets. Pricing data is always delivered relative to another asset, so the data is presented as “pairs”; for example ETH/USD is the price of ETH as denominated in USD. 

Data Streams for specific pairs are available on certain blockchains. You can look up the pairs and chains where Data Streams are supported through [https://data.chain.link/](https://data.chain.link/).

When presented with the below screen, click on “Data Streams”.   
![](img/08/image2.png)

That will take you to [https://data.chain.link/streams](https://data.chain.link/streams)—which looks like this:

![](img/08/image3.png)

 
If you click on any of the Pairs in the “Stream” Column, it will take you to the page which has important configuration details such as that asset pair’s “feed id”, bid and ask prices, and more.

## Chainlink Data Streams Use cases

Pull-based oracles enable decentralized applications to access cryptographically verifiable data that is updated at a high frequency and delivered with low latency. These properties unlock several new use cases:

1. **Perpetual Futures:** A type of financial contract that lets you lock in on an expected future price of an asset. By providing low-latency price data and helping mitigate against [frontrunning](https://en.wikipedia.org/wiki/Front_running), Chainlink Data Streams enables perpetual futures protocols deployed to blockchains to compete with traditional centralized exchanges on performance and reliability without sacrificing the inherent transparency of onchain applications.  
2. **Options**: An options contract gives a user the right to buy or sell an asset at a preset price before a certain date to protect against anticipated price gains or falls. For options protocols, Chainlink Data Streams enable timely and precise settlement (i.e. execution and fulfillment) of onchain options contracts. Additionally, Data Streams provides more detailed asset liquidity data, unlocking dynamic onchain risk management logic in the protocol to assist market participants.  
3. **Prediction Markets**: Prediction markets enable participants to protect against loss or capture gains from future outcomes.  Higher frequency data updates unlock faster markets so that users are able to act quickly in response to real-time events and be confident in the accuracy of the data used in the settlement of those contracts.

Ultimately, Chainlink Data Streams makes financial tools work better by delivering fast and accurate data without compromising on security or transparency—a critical innovation for a trustless ecosystem. 

You can learn how to use Chainlink Data Streams in your dApp by visiting the documentation here: [https://docs.chain.link/data-streams](https://docs.chain.link/data-streams)	

# Chainlink Proof of Reserve

## Chainlink Proof of Reserve Fundamentals

Proof of reserves is how businesses, institutions, or other types of organizations that hold assets prove that they hold sufficient reserves of those assets. Essentially, it’s how organizations “prove” their solvency to depositors. As these audits are commonly done by a centralized third party, they can be lengthy, time-consuming, and require manual processes.

In the onchain world, a similar proof-of-reserves mechanism plays a vital role in making digital assets safer and more transparent. . 

As developers continue to build increasingly sophisticated financial products in the digital asset ecosystem, a reliable, transparent, and decentralized standard is required to verify reserves using an automated process that does not rely on trusted intermediaries. 

Such a standard should offer the superior transparency of blockchains, smart contracts, and oracles.

This is the goal of Chainlink Proof of Reserve (PoR).

To better understand how Chainlink PoR is used, it's essential to grasp the concept of collateralization. 

Collateral is an asset of value that is provided as a “backup” in case a loan or other form of financial service is defaulted upon. Thus, collateral is any asset that is offered as security for a loan or financial obligation, which can be sold or taken by the holder of the collateral if the provider of the collateral fails to honor their financial obligation.

In blockchain-based financial services (also called decentralized finance, or DeFi for short), collateralization involves “locking up” any kind of digital asset in a smart contract to secure a loan, financial obligation, or an asset. 

For instance, in DeFi, a user might lock up Ether (ETH) as collateral to borrow another token. If they fail to repay that token or an equivalent, the ETH can be liquidated to cover the unpaid debt.

## Available Chainlink Proof of Reserve Feeds

Proof of Reserve data is powered by the same infrastructure behind Chainlink Data Feeds— known specifically as PoR Data Feeds. You can find these here: [https://data.chain.link/feeds?categories=PoR](https://data.chain.link/feeds?categories=PoR) 

For example, some available feeds are:

* Cryptocurrencies (tokens): such as ([WBTC PoR](https://data.chain.link/feeds/ethereum/mainnet/wbtc-por))  
* Real-world-assets like ETFs ([ARKB Reserves](https://data.chain.link/feeds/base/base/arkb-reserves))  
* Fiat Currency like [Colombian Pesos Reserves](https://data.chain.link/feeds/polygon/mainnet/copw-por)  
*   
* Commodities like gold ([Cache Gold PoR](https://data.chain.link/feeds/ethereum/mainnet/cachegold-por-usd) USD, Gold in grams (g))  
* Stablecoins like DAI ([DAI.e PoR](https://data.chain.link/feeds/avalanche/mainnet/dai.e-por), DAI token)  
* US T-Bill Repos ([STBT PoR](https://data.chain.link/feeds/ethereum/mainnet/stbt-por), US Treasury Bills and Repurchase Agreements (Repo))

![](img/08/image4.png)

## Chainlink Proof of Reserve Use Cases

Chainlink PoR is used in several use cases, some of which are here:

1. **Secure Mint**

PoR Secure Mint offers cryptographic guarantees that new tokens minted are backed by verifiable reserves, helping to prevent [infinite mint attacks](https://coinmarketcap.com/academy/glossary/infinite-mint-attack). Secure Mint has been integrated by stablecoins such as [STBT](https://data.chain.link/feeds/ethereum/mainnet/stbt-por) and [COPW](https://data.chain.link/feeds/polygon/mainnet/copw-por) in their token minting smart contract to help ensure reserves are sufficient before enabling the minting of any new tokens. Following this model, Proof of Reserve reference feeds can be deployed to track the collateralization and secure the minting of any stablecoin backed by offchain fiat reserves. Through this data, the economic activity of stablecoins can accelerate within DeFi not only from retail users but also from traditional institutions that are seeking to securely generate yield in the decentralized finance ecosystem.

2. **Proof of Reserve for Offchain Assets**

Stablecoins are often backed by real-life fiat currencies that live entirely offchain. Chainlink PoR provides onchain collateralization data (generated by professional auditors) to smart contract applications regarding the offchain reserves of fiat-backed stablecoins. As an example, [STBT](https://data.chain.link/feeds/ethereum/mainnet/stbt-por) Reserves provide DeFi users and applications with onchain proof regarding the assets under management (AUM) reserves of T-bills and [Repurchase Agreements](https://en.wikipedia.org/wiki/Repurchase_agreement) held in Matrixdock’s escrowed bank account, which is used to back STBT tokens.

3. **Collateralization Data Feed**

Beyond USD-backed stablecoins—which are a popular class of pegged assets within the DeFi ecosystem—Chainlink PoR feeds can also be constructed to provide collateralization data for any type of pegged asset. Assets can be pegged to fiat currencies such as GBP or commodities like gold or other “stable” assets.  This increases the transparency of new and derivative asset classes within DeFi and ultimately unlocks a whole new world of offchain assets to be securely onboarded into the digital asset ecosystem.

4. **Real-World Assets**

Chainlink PoR feeds can be used for a wide range of tokenized real-world assets (RWAs), such as real estate properties that generate verifiable cash flows. Both the ownership of the property and the escrowed bank account holding the USD cash flows generated can be audited and brought onchain, enabling smart contracts to mint trust-minimized tokenized representations of both the real estate property and its cash flow, with collateralization verified by a decentralized network of Chainlink oracles. 

Chainlink PoR can also be used to support the tokenization of other types of RWAs, such as commodities like gold and silver. For example, projects like [ION Digital Gold Certificates](https://data.chain.link/feeds/avalanche/mainnet/ion-digital-total-reserve) use Chainlink PoR to enable anyone to quickly verify onchain that their tokenized gold products are fully backed by gold reserves held in offchain custody. The PoR feeds are also used in conjunction with real world assets such as [Backed Finance](https://por.backed.fi/) and tokenized equities (eg: bIB01 PoR, bIBTA PoR, bCSPX PoR, bC3M PoR, bNVDA PoR).

5. **Onchain Systemic Stability**

Where assets are blockchain-native, Chainlink PoR is especially powerful. It can be utilized in a wide range of DeFi applications, including cross-chain asset transfers. For example, PoR can verify the balance of staked assets in liquid staking derivatives and its data can be used to automatically trigger DeFi “circuit breakers” within applications in cases where discrepancies are noticed. Let’s say that a Chainlink PoR feed determines that an onchain asset is undercollateralized. dApps can use Chainlink Automation to build in failsafes that automatically halt the creation, swapping, and liquidation of those tokens without depending on centralized human intervention. An example of this is the Aave protocol on Avalanche, where the Aave DAO community near-unanimously voted for the adoption of Chainlink PoR to validate the backing of the assets on the protocol.

Thus, Chainlink PoR is an important tool for promoting systemic stability and mitigating systemic risk in the DeFi ecosystem.
