# CLF-04 \- Chainlink CCIP

# Lesson 4: Chainlink CCIP \- Tokens

## Learning Objectives

LO1: Define Interoperability  
LO2: Introduce Chainlink CCIP  
LO3: Introduce Transporter.io  
LO4: Use Chainlink CCIP to Transfer Tokens

# Introduction to Interoperability

## **Blockchain Interoperability**

Blockchain interoperability refers to the ability of blockchains to communicate with other blockchains. The foundation of blockchain interoperability is cross-chain messaging protocols, which enable blockchains to read data from and/or write data to other blockchains.

Cross-chain messaging protocols support the creation of [cross-chain decentralized applications (dApps)](https://blog.chain.link/cross-chain-smart-contracts/), where a single unified dApp can function across multiple different [smart contracts](https://chain.link/education/smart-contracts) deployed across multiple different blockchains. Cross-chain dApps differ from multi-chain dApps in that a multi-chain dApp often deploys the same application on multiple blockchains, but each instance is an isolated set of smart contracts with no connection to other blockchains.

## **Token Bridging Mechanisms**

Token bridges allow assets to be moved across blockchains, increasing token utility by making cross-chain liquidity possible. Token bridges involve locking or burning tokens via a smart contract on a source chain and unlocking or minting tokens via a separate smart contract on the destination chain. 

### **Token Bridging Mechanisms**

There are three main token bridging mechanisms:

1. **Lock and mint:**    
- **Outgoing**: Locks tokens in a smart contract on the source chain, then mints a wrapped version of the tokens on the destination chain.   
- **Incoming**: The tokens are burned on the destination chain to unlock the original coins on the source chain.  
2. **Burn and mint:** Burn tokens on the source chain, then mint tokens to “reissue” them on the destination chain.  
3. **Lock and unlock:** Lock tokens on the source chain, then unlock the same tokens from a liquidity pool on the destination chain. This usually attracts liquidity on both sides of the bridge via incentive programs such as revenue sharing.  
   ![](img/image1.png)

## Security Considerations

Secure communication between blockchains is challenging. Cross-chain communication inherently requires security, trust, or flexibility—trade-offs that are not required for interactions that take place on a single blockchain. This also means that composability between smart contracts on different blockchains can only be achieved by making inherent trade-offs in security, trust assumptions, or configuration flexibility, which are not required for composability between smart contracts on the same chain.

# Chainlink Cross-Chain Interoperability Protocol (CCIP)

## Overview

Chainlink CCIP enables developers to build secure applications that can transfer tokens, send arbitrary messages (data), or transfer programmable tokens from one blockchain to another.   
Given the inherent risks of cross-chain interoperability, CCIP features defense-in-depth security and is powered by Chainlink's industry-standard oracle networks, which have a track record of enabling over $15 trillion in transaction value.   
**CCIP provides several the following security benefits**:

* **Multiple independent nodes** run by independent key holders.  
* **Three decentralized networks** execute and verify cross-chain transactions.  
* **Separation of responsibilities** via a distinct set of node operators, wherein nodes are not shared between the transactional DONs and the [Risk Management Network](https://docs.chain.link/ccip/concepts#risk-management-network).  
* **Increased decentralization,** with two separate codebases across one for each implementation, written in different languages.   
* **Novel risk management system,** with [level-5 security](https://blog.chain.link/five-levels-cross-chain-security/#level_5__defense-in-depth) that can adapt to emergent risks or attacks that risk the integrity of cross-chain activity.

## Cross-Chain Messaging

Cross-chain messaging refers to the ability to send arbitrary data to a smart contract on another chain. This enables developers to send encoded data, as bytes, cross-chain. These messages may be coded to trigger an informed action on the receiving smart contract, such as rebalancing an index, minting a specific NFT, or calling an arbitrary function with the sent data as custom parameters. Developers can encode multiple instructions in a single message, enabling them to orchestrate complex, multi-step tasks across multiple chains.

## CCIP Architecture 

CCIP enables a *sender* on a *source blockchain* to send a *message* to a *receiver* on a *destination blockchain*.   
CCIP has the following components to help facilitate cross-chain communication:

- **Router:** Exists on each blockchain and acts as the primary smart contract for user interactions. This contract is responsible for initiating cross-chain interactions. When transferring tokens, callers have to approve tokens for the router contract. The router contract routes the instruction to the destination-specific [OnRamp](https://docs.chain.link/ccip/architecture#onramp).  
  When a message is received on the destination chain, the Router “delivers” tokens to the user's account or the message to the receiver's smart contract.  
- **Sender:** An EOA (externally owned account) or smart contract that initiates the CCIP transaction. Both initiators can send tokens, messages, or tokens and messages.  
- **Receiver:** A smart contract or EOA. Depending on the exact scenario, the EOA can or cannot be the same address that initiates the process because some types of EOAs only exist in the source chain or the user wants to send money to another person in the destination end.

## Fee-Handling

When sending a transaction, CCIP needs additional computation to finalize the transaction on the destination. If this transaction includes a message, there are additional costs to execute the data and perform the action that particular data requires. This cost is calculated over the execution cost and the data availability.

Execution costs are directly correlated with the estimated gas usage associated with executing the transaction on the destination blockchain:

execution cost \= gas price \* gas usage \* gas multiplier

Such that:

* **Gas price**: Destination gas price. CCIP maintains a cache of destination gas prices on each source blockchain, denominated in each **feeToken**.  
* **Gas multiplier**: The scaling factor for smart execution that ensures the reliable execution of transactions regardless of destination blockchain gas spikes.  
* **Gas usage**:  gas limit \+ destination gas overhead \+ destination gas per payload \+ gas for token transfers  
    
    
* **Gas limit**: Specifies the max consumption for executing [ccipReceive()](https://docs.chain.link/ccip/api-reference/ccip-receiver#ccipreceive) on the receiver contract located on the destination blockchain. Users set the gas limit in the [extra argument field](https://docs.chain.link/ccip/api-reference/client#evmextraargsv1) of the CCIP message.   
  * **Warning**: unspent gas is NOT refunded, so be sure to carefully estimate the **gasLimit** that you set for your destination contract so CCIP can have sufficient gas to execute **ccipReceive()**.  
* **Destination gas overhead**: This is the fixed gas cost incurred on the destination blockchain by CCIP (Committing DON \+ Executing DON) and Risk Management Network.  
* **Destination gas per payload**: Variable gas depends on the length of the data field in the [CCIP message](https://docs.chain.link/ccip/api-reference/client#evm2anymessage). If there is no payload (CCIP only transfers tokens), then the value is **0**.  
* **Gas for token transfers**: Variable gas cost is for transferring tokens onto the destination blockchain. If there are no token transfers, then the value is **0**.

## Programmable Token Transfers

CCIP also provides a way to execute programmable token transfers, which enable tokens to be transferred with arbitrary data within a single transaction. This mechanism allows users to transfer tokens and send instructions (encoded as bytes) on what to do with those tokens. For example, a user could transfer tokens to a lending protocol with instructions to leverage those tokens as collateral for a loan, borrowing another asset to be sent back to the user.

# Transporter

## What is Transporter?

Transporter is an application designed to facilitate bridging tokens and messages across blockchains. Transporter is powered by Chainlink’s Cross-Chain Interoperability Protocol (CCIP). Transporter was built in association with the Chainlink Foundation and with support from Chainlink Labs to simplify access to the cross-chain economy. Features include an intuitive UI, 24/7 global support, and a [visual tracker](https://ccip.chain.link/) that allows users to continuously monitor the state of their assets and messages through every step of a transaction. Among Transporter’s early adopters are prominent venture capital firms Fourth Revolution Capital and Moonrock Capital.

CCIP achieves [the highest level of cross-chain security](https://blog.chain.link/five-levels-cross-chain-security/) by utilizing Chainlink’s time-tested oracle infrastructure, which has [enabled over $15 trillion in transaction value](https://chain.link/), and a separate Risk Management Network. Leveraging CCIP’s defense-in-depth security model, Transporter enables high-value token transfers across a wide range of blockchains.

## Network Setup

Getting testnet networks and tokens configured on a MetaMask wallet.

![](img/image2.png)  
***Add LINK: navigate to the LINK [Token Contracts](https://docs.chain.link/resources/link-token-contracts) → Select: “Add to Wallet”***  
***Select Add token, when prompted by MetaMask***

**Add Avalanche Fuji Testnet**

* Select Avalanche Fuji Testnet [on Chainlist](https://chainlist.org/?search=Avalanche&testnets=true) → Click: “Connect Wallet”  
* Once connected to [Chainlist.org](http://Chainlist.org) → Select: “Add to Metamask”  
* When prompted to allow the site to add a network → Select: “Approve”

![](img/image3.png)  
***When prompted → Select: “Switch network”***

![](img/image4.png)  
***Avalanche Fuji should now be accessible in the top left corner.***

**Add the Avalanche Fuji Testnet LINK Token to MetaMask**  
Once you are on Avalanche Fuji, you need to add the LINK token address and follow the same flow as you did when adding LINK on Ethereum Sepolia testnet.  
![](img/image5.png)  
**Add LINK (Fuji): navigate to the LINK [Token Contracts](https://docs.chain.link/resources/link-token-contracts) → Select: “Add to Wallet”**

## Get USDC Tokens in a Faucet and Add the Token to Your Wallet

This section will cover adding USDC to Avalanche Fuji testnet and requesting USDC testnet tokens.

**Add USDC to Avalanche Fuji Testnet**  
Go to USDC on Test Networks, and perform the following steps:

1. Copy the USDC address on Avalanche Fuji Testnet.  
   ![](img/image6.png)

**Copy the USDC Address**

2. In MetaMask, click the "Tokens" Tab.  
3. Click on the "+ Import tokens" at the bottom left.  
4. Paste in the USDC token contract address from Avalanche Fuji Testnet.  
   USDC address: 0x5425890298aed601595a70ab815c96711a31bc65  
5. Click the "Next" button at the bottom.  
6. Select: Import.  
7. Back on the "Tokens" tab in MetaMask, you will now see the USDC token for Avalanche Fuji Testnet.

**Get USDC Testnet Tokens Into Your MetaMask Wallet**  
Go to the [Circle Faucet](https://faucet.circle.com/) to request USDC from Avalanche Fuji testnet.

1. Select Avalanche Fuji under the Network pull-down menu.  
2. Enter your wallet address.  
3. Click “SEND 10 USDC”.

![](img/image7.png)  
**Testnet Faucet UI**

That wasn't too bad, you know how to do the network setup and you have all the testnet tokens for our exercise\!

## Using Transporter on Testnets

Access the [Transporter testnet](https://test.transporter.io) address and click on one of the **Connect Wallet** buttons.  
![](img/image8.png)  
***From Transporter → Select: Connect Wallet***  
 ![](img/image9.png)  
***Check the Box to accept Terms of Service and select your wallet option (e.g. MetaMask)***

Your MetaMask will pop-up. Confirm and we’ll be ready to start our first Transporter transaction.  
First, we need to define source and destination chains as well as the token we want to transfer.

1. Select **Ethereum Sepolia** as **From.**  
2. Select **Base Sepolia** as **To.**  
3. Select **USDC** as Token.  
4. Input the amount of 1 USDC.

![](img/image10.png)  
*This is how your transaction should appear.*

5. Now, click: Approve USDC.  
6. As default behavior, select **Approve One-Time Only** option.  
7. MetaMask will pop-up and you need to input the 1 amount in it.
8. Confirm approval.
9. Click Send.
10. MetaMask will pop up again. Confirm it and the transaction will start.
11. Verify transaction status via the CCIP Explorer: https://ccip.chain.link
12. Use the *transaction ID* to track the transaction's progress. 
13. **Transaction statuses are tracked as follows**: Committed → Source Finalized → Blessed → Waiting for Finality → Success.

# Use Chainlink CCIP to Transfer Tokens

## Create and Deploy a Smart Contract To Transfer Tokens Using Chainlink CCIP

**Connecting MetaMask to Remix**

Open up [Remix](https://remix.ethereum.org/) in the browser and go to the "DEPLOY & RUN TRANSACTIONS" icon on left side:  
![](img/image11.png)  
*Click the Ethereum icon.*  
![](img/image12.png)  
*In the “ENVIRONMENT” drop-down menu, select “Injected Provider \- MetaMask”.*

:  
![](img/image13.png)  
*Make sure you are on the Custom (43113) network, which is Avalanche Fuji Testnet.*   
**Note**: If you are connected to a different network, then go into MetaMask and connect to the Avalanche Fuji Testnet.

**Creating Your Smart Contract**

![](img/image14.png)

1) *Navigate to the file explorer, then (2) click the Create New File icon.*

Name the new Solidity file TransferUSDCBasic.sol and a new tab will open in Remix:  
![](img/image15.png)  

* Code is available here: [GitHub](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/TransferUSDCBasic.sol).  
* Copy and paste the code into the new TransferUSDCBasic.sol file.  
* Or copy and paste this following code:

# **Compile and Deploy**![](img/image16.png)

*Select Solidity Compile Icon → Compile and Deploy*

**Deploy your Contract**

* Navigate to the “DEPLOY & RUN TRANSACTIONS” icon on the left hand side. Double check that your Environment is connected to Fuji via Injected Provider.![](img/image17.png)

*Select: Deploy*

![](img/image18.png)  
*Click: Confirm to perform the transaction.* 

Upon a successful deployment, in Remix you will see:

1. The green checkmark at the bottom.  
2. Your deployed contract and address.

![](img/image19.png)  

## Send LINK To Pay Fees in the Smart Contract

Let’s send LINK to our **TransferUSDCBasic.sol** contract, so our contract can pay the usage fees.

* On Metamask, select LINK from the Tokens tab.

![](img/image20.png)  

Click "Send". ![](img/image21.png)  

* Paste in the deployed address of your **TransferUSDCBasic.sol** contract:

![](img/image22.png)  

*  Paste the address. 

![](img/image23.png)  

* Put your deployed contract address here.  
* Enter 3 LINK.  
* Click the "Next" button.

![](img/image24.png)  

* Click the "Confirm" button:

![](img/image25.png)  

* Confirm the transaction.

**Check LINK Balance in Remix**

Check the LINK balance in our TransferUSDCBasic.sol contract. Go back to Remix and your TransferUSDCBasic.sol contract.

* Copy your deployed contract's address.  
* Paste the address into the balancesOf function and click the balancesOf button.  
* Underneath you will see linkBalance: 3000000000000000000, which is 3 LINK.  

![](img/image26.png)  

Now you are ready to do a cross-chain token transfer using CCIP\!

## Possibilities To Approve the Smart Contract To Use Your USDC

You need to now approve the smart contract you just deployed to spend the USDC that belongs to you. This is how you authorize your smart contract to transfer your USDC to another chain.

Go to the USDC contract on Avalanche Fuji ([USDC Token Tracker \- Snowtrace Testnet](https://testnet.snowtrace.io/token/0x5425890298aed601595a70ab815c96711a31bc65)) and  click the “Sign In” button at the top right to connect your MetaMask wallet.  
![](img/image27.png)  

Click “MetaMask” on the far left and then it will ask you to sign a message to verify your account. Click the “Sign message” button and MetaMask will pop-up asking you a “Sign-in request” for Snowtrace Explorer. Click the “Sign-in” button on the bottom right.  
![](img/image28.png)  

* Connect MetaMask.

![](img/image29.png)  

* Sign the message.

![](img/image30.png)  

* Sign-In to Snowtrace.

Once signed in, click the “Contract” tab of the USDC contract:  
![](img/image31.png)  

In order to approve USDC for our TransferUSDCBasic.sol contract, you need to do the following steps:

1. Click on “Write as Proxy” button.  
2. Click on the approve function and it will expand to the inputs.  
3. Copy your TransferUSDCBasic.sol contract address from Remix and paste into spender (address).  
4. Enter 100000 for the value (uint256), which is 0.1 USDC.  
5. Click on the “Write” button.

![](img/image32.png)  

In Remix: Your deployed contract address.  
![](img/image33.png)  

MetaMask will pop up with a “Spending cap request for your USDC”, and since you entered in 100000 on the previous step, it will fill in 0.1 (because the USDC token has only 6 decimal places), so all you need to do is click the “Next” button at the bottom right:  
![](img/image34.png)  
***Enter the Spending Cap (optional), then select Next.***  
![](img/image35.png)  
***Select “Approve”***

## Executing the Cross-Chain USDC Transfer

In Remix, click the dropdown arrow on the transferUsdcToSepolia function:  
![](img/image36.png)  

* In  \_receiver input, paste your wallet address so you're sending yourself the USDC, but on another blockchain. It can be the same address as the one you're using on Fuji because on the Sepolia network it has different balances and history.  
* In the \_amount input, put in 100000 for 0.1 USDC.

![](img/image37.png)  
*Select: Transact*

![](img/image38.png)  
*Select: Confirm, when prompted*

In Remix, we will see a log in your Remix terminal confirming the transfer has been initiated on Fuji:  
![](img/image39.png)  

At this point you have initiated a CCIP transaction.

Congratulations\! You are now officially sending your USDC from Avalanche Fuji to Ethereum Sepolia\! The next section you will go to the CCIP Explorer to see your transaction.