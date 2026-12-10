# CLF-05 \- Chainlink CCIP

# Lesson 5: Chainlink CCIP \- Messages

## Learning Objectives

LO1: Use Chainlink CCIP to interact with smart contracts in other Blockchain  
LO2: Use Chainlink Local

# Use Chainlink CCIP To Interact With Smart Contracts On Another Blockchain

In this exercise, we will use CCIP to mint NFTs across multiple blockchains.

`CrossChainPriceNFT` is an NFT smart contract. It uses the [BTC/USD Data Feed](https://docs.chain.link/data-feeds/price-feeds/addresses?) to get the Bitcoin price.

**CrossChainPriceNFT.sol** is an NFT smart contract that uses the BTC/USD Data Feed to get the Bitcoin price.

* **Images**: Emojis that depend on the price of Bitcoin when minted. If the price is higher, then the emoji is happy, if it is lower, the emoji is sad, or if it doesn't change, the emoji remains neutral.  
* **Background Color**: Depends on which blockchain the mint command came from.  
* **SVG Image Type**: Generated onchain inside the smart contract.  
* **MetaData**: Generated onchain using base64.

## Creating a Cross-Chain NFT

1. **Open Remix IDE**: [https://remix.ethereum.org](https://remix.ethereum.org).  
2. **Select**: “Deploy & Run Transaction”.  
3. **Select Environment**: Injected Provider.  
4. **Verify**: That the chain shows Sepolia 11155111\.  
5. In the Remix File Explorer, create a new file. Name it **CrossChainPriceNFT.sol**.  
- **Code**: [CrossChainPriceNFT.sol](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/CrossChainPriceNFT.sol).  
6. Deploy the contract.

![](img/image1.png)  
*Choose the CrossChainPriceNFT Contract under the deploy tab, then select “Deploy”.* 

After confirming your transaction on Metamask, we can check this collection on [OpenSea](https://testnets.opensea.io/).

1. **Copy**: Your deployed NFT contract address.

![](img/image2.png)  

2. **Search**: Using the address of your CrossChainPriceNFT.sol.  
3. **Select your collection**: Save this link so you can check on the status of your NFTs later on.

![](img/image3.png)  

## Build a Smart Contract To Receive CCIP Messages

The **CrossDestinationMinter.sol** is prepared to receive a CCIP message and mint an NFT.

**![](img/image4.png)**  
*Open the File Explorer on Remix*

* Create a new file and name it **CrossDestinationMinter.sol.**  
* Paste the code and you will find in this [link](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/CrossDestinationMinter.sol).  
* Deploy this code to Ethereum **Sepolia**. The parameter required is the address of your deployed **CrossChainPriceNFT.sol** contract.

![](img/image5.png)

We will then test it by executing **testMint** and **testMessage** on the newly deployed contract CrossDestinationMinter.sol:  
![](img/image6.png)  

Click one of these functions, confirm the transaction, and when that's done click the other and confirm its transaction in MetaMask.

![](img/image7.png)  
*Refresh your OpenSea Collection to verify it worked.*

## Build a smart contract to send CCIP messages

## 

**CrossSourceMinter.Sol** is a smart contract that creates a CCIP message and sends it to the destination Chain using Chainlink CCIP. This sending-side smart contract will be deployed on Avalanche Fuji.

We need to switch our network to Avalanche **Fuji**. You can do the following by going into your **MetaMask** and selecting "Networks", then selecting the Avalanche **Fuji** Network. 

If you don’t already have Avalanche Fuji imported in your MetaMask extension, then select Avalanche Fuji in your MetaMask wallet. If you don't already have the Avalanche Fuji network imported in MetaMask, visit [chainlist.org](https://chainlist.org/?search=avalanche+fuji&testnets=true).

1. After switching networks to Avalanche Fuji, return to Remix and create a new file in the File Explorer tab named **CrossSourceMinter.sol.**  
2. Copy this [code](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/CrossSourceMinter.sol) and paste it into your **CrossSourceMinter.sol** file in **Remix**.  
3. In the constructor, we will paste our **CrossDestinationMinter.sol** contract address (deployed on Sepolia) as a parameter.

**Now, we will fund our contract with LINK so it can send CCIP messages and tokens.**

Click the send button and paste your **CrossSourceMinter**'s address as the destination (take the address from Remix).

![](img/image8.png)  

![](img/image9.png)  
*Send your CrossSourceMinter 5 LINK Tokens.*  
   
**Let's check that our CrossSourceMinter has received the 5 LINK.**

In Remix, select the **CrossSourceMinter.sol** contract in the **Deployed Contracts** section and select **linkBalance()**. Paste  the address of **CrossSourceMinter** and then click. It will show you the contract's LINK balance\!   
![](img/image10.png)  
*It should return 5000000000000000000 which \= 5 LINK*  
   
**Now we will mint on Sepolia from Avalanche Fuji.** 

Use the *mintOnSepolia* function on the **CrossSourceMinter.sol** contract and confirm.

![](img/image11.png)  
**Select: mintOnSepolia**

You can go to this [link](https://ccip.chain.link/) to check the transaction. ![](img/image12.png)  
*Search for the mintOnSepolia TransactionID in the CCIP Explorer.*  
   
![](img/image13.png)  

![](img/image14.png)  
*This is how your Transaction Details should look.*

![](img/image15.png)  
*Refresh your OpenSea dashboard page to see your newly minted NFT.*  
 

# 

# Chainlink Local

## Introducing Chainlink Local

Chainlink Local is an installable dependency. It provides a tool (Chainlink Local Simulator) that developers import into their Foundry and Hardhat scripts. This tool runs Chainlink CCIP locally which means developers can rapidly explore, prototype, and iterate CCIP dApps offchain, and move to testnet only when they're ready to test in a live environment.

The package exposes a set of smart contracts and scripts with which you build, deploy, and execute CCIP token transfers and arbitrary messages on a local Hardhat or Anvil (Foundry) development node. Chainlink Local also supports forked nodes.

User contracts tested with Chainlink Local can be deployed to test networks without any modifications.

## Using Chainlink Local in Remix

Create **CCIPLocalSimulator.sol** and paste the following code:

\`\`\`solidity  
pragma solidity ^0.8.19;

import {CCIPLocalSimulator} from  "https://github.com/smartcontractkit/chainlink-local/blob/main/src/ccip/CCIPLocalSimulator.sol";  
\`\`\`  
Compile it and deploy it to RemixVM. If deployment **fails**, go back to the "**Solidity compiler**" tab, toggle the "**Advanced configurations**" and under "**Compiler configuration**" check the "**Enable optimization**" check box. Then compile it and try deploying it again.  
![](img/image16.png)  
*Shows the configuration.*  
   
After that, deploy your smart contracts using addresses provided by the configuration() function (Router, LinkToken, etc.) and start interacting with and testing your smart contracts.

If you encounter the NotEnoughGasForCall custom error provided by the Router smart contract, scroll up to the "Gas Limit" section, select the "Custom" radio button and try again.  
![](img/image17.png)  
*Shows the custom gas option.*

## Testing Cross-Chain Smart Contracts Using Chainlink Local

1.  Open the [Remix IDE](https://remix.ethereum.org/) in your browser.  
2. Create the [**Sender.sol**](https://docs.chain.link/samples/CCIP/Sender.sol) file and paste the code from the link.  
3. Create the [**Receiver.sol**](https://docs.chain.link/samples/CCIP/Receiver.sol) file and paste the code from the link.

**At this point, you should have three files in your workspace:**

* **TestCCIPLocalSimulator.sol**: Imports the Chainlink CCIP local simulator contract.  
* **Sender.sol**: Contains the Sender contract that interacts with CCIP to send data to the Receiver contract.  
* **Receiver.sol**: Contains the Receiver contract that receives data from the Sender contract.

**Deploy the Contracts**

1. **Compile**: the contracts.  
2. **Under the Deploy & Run Transactions tab**: Make sure Remix VM is selected in the Environment dropdown list. Remix will use a sandbox blockchain in the browser to deploy the contracts.  
3. In the Contract dropdown list, select **CCIPLocalSimulator**:  
   1. In the list of functions, click the configuration function to retrieve the configuration details for the predeployed contracts and services needed for local CCIP simulations:  
      ![](img/image18.png)

*This shows the configuration*  
 

4. You will interact with the LINK token contract to fund the sender contract with LINK tokens. The LINK token contract is predeployed in the local simulator configuration, so you can simply load the LINK token contract instance:  
   1. Select **LinkToken** in the Contract dropdown list.  
   2. Fill in the “At Address” field with the address of the **LINK** token contract from the CCIPLocalSimulator configuration.  
   3. Click the **At Address** button.

The LinkToken contract is shown in the Deployed Contracts section.

5. **Deploy the Sender.sol contract**:  
   1. Select the Sender.sol file in the file explorer.  
   2. In the Contract drop-down list, select Sender.  
   3. Under the Deploy section, fill in the constructor parameters:  
      1. \_router: The address of the sourceRouter contract from the CCIPLocalSimulator configuration.  
      2. \_link: The address of the LINK token contract from the CCIPLocalSimulator configuration.  
   4. Click the Deploy button.

   The Sender contract is shown in the Deployed Contracts section.

6. **Deploy the Receiver.sol contract**:  
   1. Select the Receiver.sol file in the file explorer.  
   2. In the Contract dropdown list, select Receiver.  
   3. Under the Deploy section, fill in the constructor parameters:  
      1. \_router: The address of the destinationRouter contract from the CCIPLocalSimulator configuration.  
   4. Click the Deploy button.

The Receiver contract is shown in the Deployed Contracts section.

**Transfer Data From the Sender to the Receiver**

1. **Fund the sender contract with LINK tokens to pay for CCIP fees**:  
   1. Copy the address of the Sender contract from the Deployed Contracts section.  
   2. In the CCIPLocalSimulator contract, fill in the requestLINKFromFaucet function with the following inputs:  
      1. to: The address of the Sender contract.  
      2. amount: The amount of LINK tokens to transfer. For instance: 1000000000000000000\.  
   3. Click the Transact button.  
2. **Send Data From the Sender Contract to the Receiver Contract:**  
   1. Copy the address of the Receiver contract from the Deployed Contracts section.  
   2. In the Sender contract, fill in the sendMessage function with:  
      1. destinationChainSelector: The destination chain selector. You can find it in the CCIPLocalSimulator configuration.  
      2. receiver: The address of the Receiver contract.  
      3. text: The text to send. For instance: Hello\!  
   3. Remix IDE fails to estimate the gas properly for the **sendMessage** function. To work around this, you need to set the gas limit manually to **3000000\.**

   **![](img/image19.png)**

*Manually set gas to 3000000*

4. Click the Transact button.

3. **Check the Receiver Contract To Verify the Data Transfer:**  
   1. In the **Receiver** contract, click on the **getLastReceivedMessageDetails** function.  
   2. The **getLastReceivedMessageDetails** function returns the text sent from the **Sender** contract:  
      ![](img/image20.png)
      