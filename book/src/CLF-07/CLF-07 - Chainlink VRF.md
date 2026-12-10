# **CLF-07 \- Chainlink VRF**

### **Learning Objectives**

* **LO1**: Understand Chainlink VRF (Verifiable Random Function)  
* **LO2**: Learn how to use Chainlink VRF in decentralized applications

---

### **Introduction to Chainlink VRF**

#### Random Number Generation Onchain

Blockchains are deterministic, meaning the output of any input is always the same. While this ensures consistency, it poses a challenge for generating randomness onchain, as predictable outputs can be exploited. If onchain randomness is predictable, smart contracts relying on it become vulnerable to manipulation. This allows validators or participants to game the system by controlling or influencing outcomes in their favor, which undermines the integrity of decentralized applications (dApps).

#### Chainlink VRF Fundamentals

[Chainlink VRF](https://docs.chain.link/vrf/) (Verifiable Random Function) is a provably fair and verifiable random number generator (RNG) for smart contracts. It allows dApps to securely access random values while maintaining security and fairness.

For every request, Chainlink VRF generates one or more random values, along with a cryptographic proof of how the values were determined. This proof is published and verified onchain before any consuming contracts use the random values. This ensures that the results are tamper-proof and cannot be manipulated by any party, including oracle operators, miners, users, or developers.

**Key Use Cases for Chainlink VRF:**

* Building blockchain games and NFTs that rely on randomness for fairness.  
* Randomly assigning tasks or resources, such as allotting judges to cases.  
* Choosing representative samples for consensus mechanisms in decentralized protocols.

---

### **Requesting Randomness: Two Methods**

There are two primary ways to request randomness using Chainlink VRF, depending on your specific use case.

#### 1\. Subscription Method

A subscription-based approach allows you to create a subscription account funded with either [LINK](https://docs.chain.link/resources/link-token-contracts) or native tokens. You can connect multiple consumer contracts to a single subscription. Transaction costs are deducted after the randomness request is fulfilled.

**Advantages:**

* Supports multiple VRF consuming contracts under one subscription  
* Costs are deducted after the request, reducing the need to estimate each time  
* Provides more control over gas prices and reduces gas overhead  
* More random values per request compared to direct funding

**Best For:** Regular, frequent requests

#### 2\. Direct Funding Method

In this method, each consuming contract directly pays for its randomness requests using LINK or native tokens. Funds must be available in the consumer contract to cover the request.

**Advantages:**

* No need to set up a subscription account  
* Easier cost allocation, allowing the transfer of VRF costs to end users

**Best For:** Infrequent or one-off randomness requests

---

### **Using Chainlink VRF**

#### Step 1: Create and Fund a Subscription

For this exercise, we'll use the [Avalanche Fuji Testnet](https://docs.avax.network/learn/networks/fuji-testnet). Open your browser and navigate to [https://vrf.chain.link](https://vrf.chain.link).

![](img/07/image1.png)

Ensure your wallet is connected to the Avalanche Fuji Testnet, then select **Create Subscription**. On the **Create Subscription** page, enter a name for your subscription (optional) and click **Create Subscription** again.

![](img/07/image2.png)

Next, you will **sign** and **confirm** the following metamask transactions. Afterwards, you will see the following pop-up on your subscription page. You must wait a few seconds for the transaction to be confirmed, after which you will see **Add funds**, which you must select.

![](img/07/image3.png)

After you click **Add funds**, you will be prompted to enter an amount of **LINK** tokens (if you need more Testnet LINK tokens and AVAX tokens, head to [https://faucets.chain.link/fuji](https://faucets.chain.link/fuji)).

For this demo, we will add **10 LINK**, and then **Confirm** the transaction.

![](img/07/image4.png)

Select **Confirm**.

Now we will be directed to the **My Subscriptions** page. From this page we need to copy our **ID** which is our **subscriptionId**.

![](img/07/image5.png)

Make sure to make note of your **subscriptionId.**

#### Step 2: Build a Consumer Contract

We will now build a simple NFT game called "Runners" that utilizes Chainlink VRF for randomness.

![](img/07/image6.png)

Go to [Remix](https://remix.ethereum.org/), create a file named `Runners.sol`. Paste the provided code into this file, ensuring that the compiler version you use matches the pragma statement. To adjust your Remix compiler refer to the compiler version in the pragma statement below:

\[Insert code block from [https://cll-devrel.gitbook.io/bootcamp-2024/8.-random-numbers-with-chainlink-vrf/hands-on-game-using-vrf](https://cll-devrel.gitbook.io/bootcamp-2024/8.-random-numbers-with-chainlink-vrf/hands-on-game-using-vrf) \]  —- Looks like below \-—-

| *// SPDX-License-Identifier: MIT*pragma solidity 0.8.19;*// Deploy this contract on Fuji*import "@openzeppelin/contracts@4.6.0/token/ERC721/extensions/ERC721URIStorage.sol";import "@openzeppelin/contracts@4.6.0/utils/Counters.sol";import "@openzeppelin/contracts@4.6.0/utils/Base64.sol";import "@chainlink/contracts/src/v0.8/interfaces/VRFCoordinatorV2Interface.sol";import "@chainlink/contracts/src/v0.8/vrf/VRFConsumerBaseV2.sol";contract Runners is ERC721, ERC721URIStorage, VRFConsumerBaseV2  {    using Counters for Counters.Counter;    using Strings for uint256;    *// VRF*    event RequestSent(uint256 requestId, uint32 numWords);    event RequestFulfilled(uint256 requestId, uint256\[\] randomWords);    struct RequestStatus {        bool fulfilled; *// whether the request has been successfully fulfilled*        bool exists; *// whether a requestId exists*        uint256\[\] randomWords;    }    mapping(uint256 \=\> RequestStatus) public s\_requests; */\* requestId \--\> requestStatus \*/*              *// Fuji coordinator*    *// https://docs.chain.link/docs/vrf/v2/subscription/supported-networks/*    VRFCoordinatorV2Interface COORDINATOR;    address vrfCoordinator \= 0x2eD832Ba664535e5886b75D64C46EB9a228C2610;    bytes32 keyHash \= 0x354d2f95da55398f44b7cff77da56283d9c6c829a4bdf1bbcaf2ad6a4d081f61;    uint32 callbackGasLimit \= 2500000;    uint16 requestConfirmations \= 3;    uint32 numWords \=  1;    *// past requests Ids.*    uint256\[\] public requestIds;    uint256 public lastRequestId;    uint256\[\] public lastRandomWords;    *// Your subscription ID.*    uint64 public s\_subscriptionId;    *//Runners NFT*    Counters.Counter public tokenIdCounter;    string\[\] characters\_image \= \[        "https://ipfs.io/ipfs/QmTgqnhFBMkfT9s8PHKcdXBn1f5bG3Q5hmBaR4U6hoTvb1?filename=Chainlink\_Elf.png",        "https://ipfs.io/ipfs/QmZGQA92ri1jfzSu61JRaNQXYg1bLuM7p8YT83DzFA2KLH?filename=Chainlink\_Knight.png",        "https://ipfs.io/ipfs/QmW1toapYs7M29rzLXTENn3pbvwe8ioikX1PwzACzjfdHP?filename=Chainlink\_Orc.png",        "https://ipfs.io/ipfs/QmPMwQtFpEdKrUjpQJfoTeZS1aVSeuJT6Mof7uV29AcUpF?filename=Chainlink\_Witch.png"    \];    string\[\] characters\_name \= \[        "Elf",        "Knight",        "Orc",        "Witch"    \];    struct Runner {        string name;        string image;        uint256 distance;        uint256 round;    }    Runner\[\] public runners;    mapping(uint256 \=\> uint256) public request\_runner; */\* requestId \--\> tokenId\*/*    constructor(uint64 subscriptionId) ERC721("Runners", "RUN")        VRFConsumerBaseV2(vrfCoordinator)            {        COORDINATOR \= VRFCoordinatorV2Interface(vrfCoordinator);        s\_subscriptionId \= subscriptionId;        safeMint(msg.sender,0);    }    function safeMint(address to, uint256 charId) public {        uint8 aux \= uint8 (charId);        require( (aux \>= 0) && (aux \<= 3), "invalid charId");        string memory yourCharacterImage \= characters\_image\[charId\];        runners.push(Runner(characters\_name\[charId\], yourCharacterImage, 0, 0));        uint256 tokenId \= tokenIdCounter.current();        string memory uri \= Base64.encode(            bytes(                string(                    abi.encodePacked(                        '{"name": "', runners\[tokenId\].name, '",'                        '"description": "Chainlink runner",',                        '"image": "', runners\[tokenId\].image, '",'                        '"attributes": \[',                            '{"trait\_type": "distance",',                            '"value": ', runners\[tokenId\].distance.toString(),'}',                            ',{"trait\_type": "round",',                            '"value": ', runners\[tokenId\].round.toString(),'}',                        '\]}'                    )                )            )        );        *// Create token URI*        string memory finalTokenURI \= string(            abi.encodePacked("data:application/json;base64,", uri)        );        tokenIdCounter.increment();        \_safeMint(to, tokenId);        \_setTokenURI(tokenId, finalTokenURI);    }    function run(uint256 tokenId) external returns (uint256 requestId) {        require (tokenId \< tokenIdCounter.current(), "tokenId not exists");        *// Will revert if subscription is not set and funded.*        requestId \= COORDINATOR.requestRandomWords(            keyHash,            s\_subscriptionId,            requestConfirmations,            callbackGasLimit,            numWords        );        s\_requests\[requestId\] \= RequestStatus({            randomWords: new uint256\[\](0),            exists: true,            fulfilled: false        });        requestIds.push(requestId);        lastRequestId \= requestId;        emit RequestSent(requestId, numWords);        request\_runner\[requestId\] \= tokenId;        return requestId;          }    function fulfillRandomWords(        uint256 \_requestId, */\* requestId \*/*        uint256\[\] memory \_randomWords    ) internal override {        require (tokenIdCounter.current() \>= 0, "You must mint a NFT");        require(s\_requests\[\_requestId\].exists, "request not found");        s\_requests\[\_requestId\].fulfilled \= true;        s\_requests\[\_requestId\].randomWords \= \_randomWords;        lastRandomWords \= \_randomWords;        uint aux \= (lastRandomWords\[0\] % 10 \+ 1) \* 10;        uint256 tokenId \= request\_runner\[\_requestId\];        runners\[tokenId\].distance \+= aux;        runners\[tokenId\].round \++;        string memory uri \= Base64.encode(            bytes(                string(                    abi.encodePacked(                        '{"name": "', runners\[tokenId\].name, '",'                        '"description": "Chainlink runner",',                        '"image": "', runners\[tokenId\].image, '",'                        '"attributes": \[',                            '{"trait\_type": "distance",',                            '"value": ', runners\[tokenId\].distance.toString(),'}',                            ',{"trait\_type": "round",',                            '"value": ', runners\[tokenId\].round.toString(),'}',                        '\]}'                    )                )            )        );        *// Create token URI*        string memory finalTokenURI \= string(            abi.encodePacked("data:application/json;base64,", uri)        );        \_setTokenURI(tokenId, finalTokenURI);    }    function getRequestStatus(        uint256 \_requestId    ) external view returns (bool fulfilled, uint256\[\] memory randomWords) {    }    *// The following functions are overrides required by Solidity.*    function tokenURI(uint256 tokenId)        public view override(ERC721, ERC721URIStorage) returns (string memory)    {        return super.tokenURI(tokenId);    }    function \_burn(uint256 tokenId) internal override(ERC721, ERC721URIStorage)    {        super.\_burn(tokenId);    }} |
| :---- |

In our constructor, you can see we are passing in a **subscriptionId** which means we must use the **subscriptionId** from earlier.

Now we want to head back to **Remix** to the **Deploy and run transactions** tab. Select Environment **Injected Provider \- Metamask** and make sure we are still on Avalanche Fuji Network (43113).

Then with our copied **subscriptionId** we will deploy the `Runners.sol` contract by selecting the orange **Deploy** button.

![](img/07/image7.png)

Paste in your **subscriptionId** and select **Deploy**.

#### **Step 3: Finding Our NFT Onchain**

In our constructor we minted an NFT, so now we will go to [the testnets version of OpenSea](https://testnets.opensea.io/) and take a look at our NFT. To do this, you must copy your **Contract Address**. Please note, Opensea does not support all testnets, but it does support Avalanche Fuji. Here is a [list of testnets that Opensea supports](https://docs.opensea.io/reference/supported-chains#testnets).

Next, paste your contract address in the **OpenSea Search** bar and select your collection. You should now see a minted **Elf** NFT.

![](img/07/image8.png)

#### Step 3: Link Your Contract to the VRF Subscription

We now want to take our copied **contract address** and head back to our **VRF Subscription** page ([https://vrf.chain.link](https://vrf.chain.link/)). On this page, we need to select **Add Consumer**.   

![](img/07/image9.png)  

This will prompt you to enter your consumer address, where you must paste your contract address and click **Add consumer.**  

**![](img/07/image10.png)**

Select **Add consumer**.

#### Step 4: Request Random Numbers

Once this transaction is confirmed, use Remix to interact with your deployed contract by invoking the `run()` function to request a random number, passing in **0** for the parameter **tokenId**. Then click **transact** to execute the function.  

![](img/07/image11.png)

Once the transaction has been executed, scroll down until you see the blue **lastRequestId** function and select it. This will return the **requestId** which is long number used  for your call to VRF. Make sure to copy this.

![](img/07/image12.png)

After some time has passed we will paste this **requestId** into the blue **s\_requests** function, and we should expect to see the following as **true.**

**![](img/07/image13.png)**

Notice that both **fulfilled** and **exists** are **true**. Next, we will call the blue **runners** function, passing **0** as a parameter.

![](img/07/image14.png)

You will notice that your value for **distance** may be different than in the above example where the value is **50**. This is because Chainlink VRF was used to generate this number randomly, we cannot predict it or know it in advance\!

#### Step 5: Viewing Our NFT Updates 

Lastly, we will head back to [the testnets version of OpenSea](https://testnets.opensea.io/) and view the previously minted NFT. 

![](img/07/image15.png)

Be sure to click the **…** symbol in the upper right side of the screen to reveal **Refresh metadata**.

![](img/07/image16.png)

Scroll down and open the **Levels** tab, there you will see that the NFT metadata has been updated with our new changes. Congratulations\!  
---

### **Core Concepts in Chainlink VRF**

* **Provably Fair Randomness**: The cryptographic proofs generated alongside random numbers are a cornerstone of Chainlink VRF, ensuring tamper-proof randomness in dApps.

* **Security Considerations**: Chainlink VRF uses highly secure decentralized oracle networks to ensure randomness is not compromised, safeguarding dApp fairness.

* **Gas Efficiency**: The subscription model not only reduces the gas overhead but also makes VRF more accessible for projects with higher randomness demand.

---

### **Conclusion**

Chainlink VRF offers developers a secure, verifiable way to generate randomness onchain, which is essential for building fair and tamper-proof dApps. Whether it’s for games, resource allocation, or consensus mechanisms, Chainlink VRF ensures unpredictability and trust, driving the decentralized vision forward.

In our next lesson, **CLF08—Chainlink Data Streams and Chainlink Proof of Reserve** you will learn how **Chainlink Data Streams** provide real-time, low-latency data feeds directly to smart contracts, enabling decentralized applications (dApps) to access accurate, high-frequency data (like price feeds or weather data). They solve the problem of unreliable and outdated information for onchain applications that require real-time external data. 

We will also cover **Chainlink Proof of Reserve (PoR)** and how it allows smart contracts to verify the collateralization of assets in offchain reserves through automated, tamper-proof audits. This solves the problem of transparency in stablecoins, wrapped assets, and other tokenized real-world assets, ensuring their onchain value is backed by real reserves.
