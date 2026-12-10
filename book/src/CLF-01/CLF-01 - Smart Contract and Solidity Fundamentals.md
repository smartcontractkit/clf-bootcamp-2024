# **CLF-01 \- Smart Contract and Solidity Fundamentals**

### **Learning Objectives**

* **LO1**: Understand Solidity Fundamentals  
* **LO2**: Introduction to Smart Contract Libraries  
* **LO3**: Build an ERC20 Token  
* **LO4**: Build an NFT

---

## Solidity Fundamentals

#### **What is Solidity?**

[Solidity](https://docs.soliditylang.org/en/v0.8.27/) is a high-level, object-oriented programming language for writing smart contracts. It is a curly-bracket language similar to C++, Python, and JavaScript. It is statically typed and designed to run on the Ethereum Virtual Machine (EVM). Solidity supports inheritance, libraries, complex user-defined types, and other powerful features, making it a flexible tool for building decentralized applications (dApps).

#### **Solidity Versions and Smart Contract Structure**

Solidity evolves continuously, with new versions offering optimizations, security enhancements, and additional features. Each Solidity file starts with a `pragma` directive that specifies the compiler version required to ensure compatibility and stability during deployment.

##### **Typical Smart Contract Structure:**

* **Pragma directive**: Specifies the Solidity compiler version (e.g., `pragma solidity ^0.8.0;`).  
* **Contract Declaration**: Defines the contract and its name.  
* **State Variables**: Data that will be stored on the blockchain.  
* **Constructor**: A special function that runs once when the contract is deployed, typically initializing state variables.  
* **Functions**: Define the contract's behavior and interactions with state variables.  
* **Modifiers and Access Control**: Control access to functions and enforce conditions.  
* **Events**: Log information that external applications can listen to.  
* **Library Imports (optional)**: Enable the contract to use external libraries.

Understanding Solidity’s versioning practices and the structure of smart contracts is crucial for any developer looking to work with Ethereum. Solidity’s continuous evolution ensures it remains at the forefront of decentralized development.

#### **State Variables and Parameters**

In Solidity, **state variables** represent the persistent data stored on the blockchain, while **parameters** are temporary inputs passed to functions. State variables exist throughout the contract’s lifecycle, while parameters only exist during function execution and are not stored permanently.

Code example:

[Link](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/Register.sol)

#### **Initializing Contracts Using Constructors**

A constructor is a special function in Solidity that runs only once, during the contract deployment. It is mainly used to set initial state variables or assign ownership to a contract.

---

## Visibility Specifiers in Solidity

Visibility specifiers define how and where functions and state variables can be accessed:

* **Public**: Accessible by anyone, both inside and outside the contract.  
* **External**: Accessible only from outside the contract. Internal functions cannot call external functions.  
* **Internal**: Accessible only within the current contract and derived contracts.  
* **Private**: The most restrictive; accessible only within the contract they are defined in, not by derived contracts.

Choosing the correct visibility for functions and state variables is crucial for writing secure and efficient contracts.

#### **Permissions and Access Control**

Permissions are critical in Solidity, particularly in decentralized environments. Solidity uses **modifiers** to impose conditions on function execution, allowing developers to check permissions or ensure only authorized entities can perform certain actions.

Code example: 

[Link](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/RegisterAccess.sol)

## What Is ABI (Application Binary Interface)?

The Contract Application Binary Interface (ABI) is the standard way to interact with contracts in the Ethereum ecosystem, both from outside the blockchain and for contract-to-contract interaction. Data is encoded according to its type, as described in this specification. The encoding is not self-describing and thus requires a schema to decode.

We assume that the interface functions of a contract are strongly typed, known at compilation time, and static. We assume that all contracts will have the interface definitions of any contracts they call available at compile-time.

## Smart Contract Libraries

### Introduction to Smart Contract Libraries

In Solidity, [libraries](https://ethereum.org/en/developers/docs/smart-contracts/libraries/) are reusable chunks of code that can be shared across multiple contracts. They help developers organize and reuse common logic, reducing code duplication and streamlining contract development. Though similar to contracts, libraries come with specific restrictions that make them more efficient and secure when used properly.

* **Statelessness**: Libraries cannot maintain state variables, meaning they don’t store any data between function calls. This makes them ideal for utility functions that handle data transformations or calculations without modifying the contract’s state.

* **Reusability**: By encapsulating common logic within a single library, developers can reuse the same code across different contracts. This not only reduces redundancy but also simplifies maintenance, as updates to the logic only need to be made in one place.

* **No Inheritance**: Unlike contracts, libraries cannot be inherited. However, they can still be used within contracts either by calling their functions directly or by attaching their functions to data types using the `using for` directive, allowing for flexible use.

* **Gas Efficiency**: Libraries optimize gas consumption by being deployed only once. Contracts that use the library can reference it without redeploying the same code, which saves both storage and deployment costs.

* **Security**: Centralizing well-audited code within libraries helps improve the overall security of smart contracts. Since libraries do not modify the state of the calling contract, they also reduce the risk of state manipulation attacks, ensuring a more secure contract architecture.


Solidity libraries come in two main types: **Embedded Libraries** and **Linked Libraries**.

* **Embedded Libraries:** They are deployed with the contract that uses them. The library code is copied into the contract's bytecode, meaning the library functions are directly accessible as if they were part of the contract itself.

* **Linked Libraries:** Linked libraries are deployed separately and linked to contracts after deployment. The library’s address is included in the contract bytecode, and the functions are called externally at runtime. This approach is more gas-efficient for large libraries or when multiple contracts share the same library.

## Using the OpenZeppelin Contracts Wizard

The [OpenZeppelin Contract Wizard](https://wizard.openzeppelin.com/) is a user-friendly online tool designed to simplify the creation of smart contracts by allowing developers to generate customized Solidity contracts without writing code from scratch. The tool is particularly useful for those who are new to smart contract development or for experienced developers who want to quickly scaffold a contract with best practices and security features in place.

The Contract Wizard is part of the OpenZeppelin Contracts library, which is open-source and widely used in the blockchain community. Developers can freely use, modify, and contribute to the generated contracts.

# Build an ERC20 Token

In this tutorial, you will learn how to create a token contract using OpenZeppelin's standard implementation, compile it using the [Remix IDE](https://remix.ethereum.org/), and then deploy it to the Ethereum blockchain.

### Requirements

1. **Install Metamask:** If you don’t have it, check the Lesson “Wallets and Testnets” to install and configure it.

2. **Access Remix**: Remix is an online Integrated Development Environment (IDE) specifically designed for writing, testing, and deploying Solidity contracts. Open your web browser and navigate to the [Remix IDE](https://remix.ethereum.org/).

## Create, Compile, and Deploy an ERC20 Token

**Create a new Workspace in Remix:** At the top of the File Explorer panel, click on the **WORKSPACES** dropdown menu.

![](img/01/image1.png)

Select **create a new workspace** to start a new workspace. On the template explorer, select the **BLANK** option by clicking **Create**. This will create a blank project.

![](img/01/image2.png)

Give a name for your workspace.  In this example we are going to use **Bootcamp**. After that, click on the button **OK**.

![](img/01/image3.png)

**Open a New File in Remix:** In the Remix IDE, go to the **File Explorer** icon on the left-hand side.

![](img/01/image4.png)

Click the File icon to create a new file and name it **MyToken.sol**.

![](img/01/image5.png)  
**Copy and Paste the Token Contract Code:** You can create your token using the [Openzeppelin Wizard](https://wizard.openzeppelin.com/). However for now, you should use this pre-generated [one](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/Token.sol).

// SPDX-License-Identifier: MIT  
pragma solidity 0.8.19;  
import "@openzeppelin/contracts@4.6.0/token/ERC20/ERC20.sol";  
import "@openzeppelin/contracts@4.6.0/access/AccessControl.sol";  
contract Token is ERC20, AccessControl {  
    bytes32 public constant MINTER\_ROLE \= keccak256("MINTER\_ROLE");  
    constructor() ERC20("Chainlink Bootcamp 2024 Token", "CLBoot24") {  
        \_grantRole(DEFAULT\_ADMIN\_ROLE, msg.sender);  
        \_grantRole(MINTER\_ROLE, msg.sender);  
    }  
    function mint(address to, uint256 amount) public onlyRole(MINTER\_ROLE) {  
        \_mint(to, amount);  
    }  
    function decimals() public pure override returns (uint8) {  
        return 2;  
    }      
}

Copy the above code and paste it into your **MyToken.sol** file in Remix.

**Select the Compiler Version:** On the left sidebar in Remix, click on the **Solidity Compiler** tab (represented by a Solidity logo).

![](img/01/image6.png)

Make sure the compiler version is set to 0.8.0 or later, as indicated in the pragma directive (**pragma solidity ^0.8.0;**).The ^ symbol tells the compiler that any version above 0.8.0 can be used. Without the symbol, only version 0.8.0 would be allowed.

![](img/01/image7.png)  
**Compile the Contract:** You can always compile your contract by clicking on the **Compile** **MyToken.sol** button. However,ut you can make Remix compile it automatically by checking the box **Auto compile**.

**![](img/01/image8.png)**  
If there are no errors, the contract will compile successfully, and you’ll see a green checkmark.

![](img/01/image9.png)

**Select Environment:** At this point you can deploy your token to the network. To do that, you have to connect your Metamask in Remix. If you do not remember how to do that, you can check it out in the lesson **Introduction to Solidity.**

**Deploy the Contract:** Go to the **Deploy and Run transaction** page by clicking on the Ethereum icon.

![](img/01/image10.png)  

In the Contract dropdown, select **MyToken.sol**.

![](img/01/image11.png)

Click **Deploy**.

![](img/01/image12.png)  

Confirm you are deploying on the Metamask plugin on your browser by clicking **Confirm**.

![](img/01/image13.png)

## Check Total Token Supply and Balances

Once your contract is deployed, you can view it in the **Deployed Contracts** section. Here, you will find all the functions available within the contract, allowing you to interact with them directly.

![](img/01/image14.png)

You can pin your contract by clicking on the **pin** icon. This will save your contracts if you want to close Remix and continue another time. Note that pinning is workspace specific, so make sure you open the same Remix workspace in subsequent modules when you need to access this Token Contract.

![](img/01/image15.png)

To check the total supply of your token, simply call the ***totalSupply()*** method. 

If you want to view the balance of a specific wallet, use the ***balanceOf()*** method and pass the wallet address as a parameter. Currently, your token will not have any tokens minted, so the result will be **0** for both methods.

![](img/01/image16.png)

![](img/01/image17.png)

## Adding Your Token to a Web Wallet

If you deployed your contract on a testnet, you can easily add your token to MetaMask by following these steps:

1. **Locate the Contract Address:**  
   1. After deploying your token contract, you will receive a contract address. This address uniquely identifies your token on the blockchain.

   2. In Remix, you can find this address in the **Deployed Contracts** section, or it may be provided directly after deployment in the transaction details.

2. **Copy the Address:**  
   1. Click on the **copy-paste** icon to copy it to your clipboard. You’ll need this address to add the token to MetaMask.

   ![](img/01/image18.png)

3. **Access Metamask:**  
   1. Open your MetaMask wallet by clicking on the **MetaMask extension** icon in your browser.

   ![](img/01/image19.png)

4. **Select the Correct Network:**  
   1. Ensure that you are on the right network, which in this example should be **Sepolia**.

   **![](img/01/image20.png)**

5. **Go to the Tokens Tab:**  
   1. In MetaMask, navigate to the **Tokens** tab. This is where you can manage all the tokens associated with your wallet.

6. **Add a New Token:**  
   1. Scroll down and click on the **Import tokens** link.

   ![](img/01/image21.png)

2. One the next screen, select the tab **Custom token**.

7. **Enter the Token Contract Address:**  
   1. In the Token Contract Address field, paste the token contract address that you copied earlier.  
   2. Check if the information is correct (Address, Token Symbol, and Decimals).

   ![](img/01/image22.png)

8. **Confirm and Add:**  
   1. Click **Next** to confirm the information.  
   2. On the next screen, click **Import** to finalize the process.

   ![](img/01/image23.png)

## Minting Tokens

Our token has no supply. To increase the supply of tokens, we have to call the method **mint()** from our contract

To do this, go to the tab **Deploy & Run Transactions**.

![](img/01/image24.png)

Find your Token and expand the tab so you can see the methods.

![](img/01/image25.png)

Find the method **mint** and expand it to check the parameters.

![](img/01/image26.png)  
![](img/01/image27.png)

The parameter **to:** will be used to input the address you want to receive the minted tokens.

The parameter **amount:** will be used to input the amount you want to mint.

We will create 100 tokens by setting the **amount value** as **10000**. Please note that our Token will have 2 decimals, which means that if we want to make 100 tokens, we have to put in a value of **10000**.  

![](img/01/image28.png)

To confirm the transaction, click on the **transact** button and **Confirm** the transaction in your Metamask wallet.

![](img/01/image29.png)

Now you can check to see if your balance has increased.

![](img/01/image30.png)

## Allowance and Token Approvals

Token approvals enable a contract to spend your tokens. This feature is commonly used in DeFi applications that need to transfer ERC20 tokens from your wallet to another wallet or contract. 

To use this feature, you can call the **approve()** method, specifying the address that will use your tokens and the amount they are allowed to spend. You can always verify if a contract has permission to spend your tokens by calling the **allowance()** method.

![](img/01/image31.png)  
![](img/01/image32.png)

# Building an NFT

## Using Oppen Zeppelin Contracts Wizard

The [Open Zeppelin Contracts Wizard](https://wizard.openzeppelin.com/) is an interactive smart contract generator based on [**OpenZeppelin Contract**](https://www.openzeppelin.com/contracts).

In this exercise, we will create a simple NFT contract. When you first open the wizard, you will see an interface with options for the type of contract you want to create, including ERC20, ERC721, ERC1155, Governor, and Custom. 

We will be selecting the **ERC721** option as this is the token standard for NFTs.

![](img/01/image33.png)

On the left side you’ll notice the `Settings` tab. This is where we can configure various features for our NFT. We will be setting the following:

* Name  
* Symbol  
* Mintable  
* Auto-increment Ids

![](img/01/image34.png)

You will notice that as you click various options, the code is automatically filled out for you. This makes it very quick and easy to generate templates for these contracts. 

Congratulations\! You now understand the difference between the **ERC20 Token** you deployed and minted previously and an **ERC721 Token** contract. 

In the upcoming **CLF-07 \- Chainlink VRF Training Course**, you will learn how to take this newfound knowledge and utilize **Chainlink VRF** to add randomness to an NFT, creating a lot more fun for your users\! 

![](img/01/image35.png)

---

# Conclusion

[Solidity](https://docs.soliditylang.org/en/v0.8.27/) is a powerful and evolving language for building decentralized applications on [Ethereum](https://ethereum.org/en/developers/docs/). By mastering its fundamentals—from state variables to modifiers, visibility specifiers, and smart contract libraries—students can confidently develop efficient, secure smart contracts. This course aims to provide the foundational knowledge necessary to build real-world applications with Solidity.

In our next lesson, **CLF02 \- Oracles and Chainlink Data Feeds,** you will learn about the Chainlink Data Feeds service and how blockchain Oracles create a reliable bridge between offchain and onchain data, which enables smart contracts to interact with the real world while maintaining the blockchain’s core principles of decentralization, trustlessness, and security.
>