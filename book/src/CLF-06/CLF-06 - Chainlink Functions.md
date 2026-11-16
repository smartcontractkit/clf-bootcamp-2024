CLF-06 \- Chainlink Functions

Learning Objectives

LO1: Introduce Chainlink Functions  
LO2: Use Chainlink Functions Playground  
LO3: Use Chainlink Functions

# Chainlink Functions

Chainlink Functions is a powerful tool that enables developers to connect smart contracts to any public data source exposed via an API endpoint. Functions greatly expands the power of smart contracts by enabling them to exchange data with public APIs, IoT devices, and enterprise systems in a secure and decentralized manner.

At its core, Chainlink Functions solves the problem of interconnectivity between blockchains and traditional web applications—unlocking an entire Internet’s worth of data onchain.

## Chainlink Functions Benefits

1. **API Connectivity**: Chainlink Functions enables smart contracts to connect with any traditional Internet-based public API, aggregate and transform the data fetched from APIs, and then return values onchain. Without Functions, smart contracts are effectively incapable of accessing any data that exists outside of the blockchain that it runs on. Not being able to access the broader world of data severely limits the functionality of smart contracts.

2. **Custom Computation**: Users can run custom JavaScript code to supplement the computations done by their smart contract. With this feature, code that would otherwise be costly or slow to run on the blockchain can be “moved” to an offchain “serverless” compute environment. The result: decentralized applications are more economical and efficient. And ultimately, developers can focus on application logic rather than infrastructure management.  

3. **Decentralized Infrastructure**: Chainlink Functions are supported and executed on Chainlink-powered decentralized oracle networks ([DONs](https://chain.link/education-hub/hybrid-smart-contracts#:~:text=As%20outlined%20in%20the%20Chainlink,that%20smart%20contracts%20can%20support.)). DONs are a decentralized network of nodes—nodes that can be created and operated by community members—that are trust-minimized and perform computations securely by retaining the cryptographic benefits of blockchain technology. Decentralization reduces the dependence on, and vulnerability to, centralized infrastructure that defines traditional web-based services. [This setup enables smart contracts to access offchain data](https://chain.link/education/blockchain-oracles#decentralized-oracles) and perform complex calculations without the vulnerability of relying on a single source of computation.  

4. **Offchain, but with Consensus**: Chainlink Functions operates through the DON, where each node executes user-provided JavaScript code in a serverless environment. The results from these executions are aggregated using Chainlink's [Offchain Reporting (OCR) Protocol](https://docs.chain.link/architecture-overview/off-chain-reporting). This consensus step ensures that the final result is secure, trust-minimized, and consensus-driven. In other words, DONs provide blockchain benefits without the blockchain costs.

## To Use Chainlink Functions, You Must First Do the Following:

1. Make sure your MetaMask wallet is set up and configured correctly in your browser.
2. Make sure your wallet is connected to a test blockchain network such as Ethereum Sepolia, Arbitrum Sepolia, Avalanche Fuji, or other Chainlink-compatible testnets.
3. Get the correct native test token for that network from the [Chainlink Faucet](https://faucets.chain.link/).
4. Get testnet LINK tokens using the faucet link above. Testnet LINK tokens are necessary to fund your usage of Chainlink Functions.
5. [Create a Functions Subscription.](https://functions.chain.link/sepolia/new) This subscription enables you, as the wallet owner, to control which smart contracts are authorized to use the Chainlink Functions service. Subscriptions also hold your LINK balance to fund the use of Chainlink Functions.

If the subscription concept is confusing, no worries. Let’s walk through it step by step.

## Create a Subscription on Chainlink Functions

To create a subscription on Chainlink Functions, follow these steps:

### **Connect Your Wallet**

Go to the Chainlink Functions page at [Chainlink Functions](https://functions.chain.link/) and click on "Create Subscription." Connect your wallet to proceed:

![](img/06/image1.png)

### ![](img/06/image2.png)

### **Set Up Your Subscription**

After connecting your wallet and triple-checking you are on the **Ethereum Sepolia testnet**, follow these next steps:

1. Add your email address (\#1)
2. Put in “Chainlink Certification” for “Subscription name” (\#2)
3. Accept the privacy policy and click the “Create Subscription” button (\#3)

![](img/06/image3.png)

You need to accept the Functions Terms of Service to use Chainlink Functions. This is an onchain action, so you’ll accomplish this through your MetaMask wallet.

Accept the ToS, and then make sure your MetaMask window is open and visible.

Sometimes, depending on how the windows are showing on your computer, the MetaMask window will be open but hidden behind other windows.

In MetaMask, click “Confirm” to authorize the creation of your Functions Subscription.

# ![](img/06/image4.png)

Once MetaMask notifies you that this transaction has completed (it could take a few seconds), “sign the message included in the transaction (screenshots below for reference) to save your subscription name and email address.

# ![](img/06/image5.png)

Note how the message shows you the wallet address with which you are authorizing these transactions, and the Subscription ID that you’re in the process of creating\!

# ![](img/06/image6.png)

On the following page, if you need testnet LINK, click on “Get test LINK” (\#1). Also make sure you have Sepolia Eth in your wallet (you can get it from the [Chainlink Sepolia Faucet](https://faucets.chain.link/sepolia)).

To fund your Functions Subscription, put in `5` for the LINK amount (\#2) and then click the “Add funds” (\#3):

# ![](img/06/image7.png)

Next, confirm the transaction to send testnet LINK from your wallet address to your Functions Subscription. Remember, LINK tokens are necessary to fund your usage of Chainlink Functions.

After MetaMask pops up, click the “Confirm” button at the bottom right to approve adding funds:

# ![](img/06/image8.png)

Once the transaction is done, you will see this page:  
![](img/06/image9.png)  
A “Consumer” is the smart contract that you authorize to interact with Chainlink Functions. Simply put, the smart contract is what’s actually “consuming” the Chainlink Functions service.

We will add a consumer contract later on. For now, navigate back to [the Chainlink Functions Webpage](https://functions.chain.link/) to see your new subscription with its Name (\#1), ID (\#2), and the LINK balance (\#3):

![](img/06/image10.png)

# Use Chainlink Functions

## Example: Build a Smart Contract To Call a Weather API With Chainlink Functions

To build a smart contract that calls a weather API using Chainlink Functions, open [Remix](https://remix.ethereum.org/) in a new tab and create a new Solidity file by going to the “FILE EXPLORER” (\#1) and clicking the “Create new file” icon (\#2):

![](img/06/image11.png)

Name the new file `WeatherFunctions.sol`:

![](img/06/image12.png)

Copy and paste the below code snippet. The code is also available on [GitHub](https://github.com/solangegueiros/chainlink-bootcamp-2024/blob/main/WeatherFunctionsSepolia.sol), but should be copy-pastable using the below. Explanatory comments are prefixed with “//”.

```javascript
// SPDX-License-Identifier: MIT
pragma solidity 0.8.19;

// Deploy on Sepolia

import {FunctionsClient} from "@chainlink/contracts/src/v0.8/functions/dev/v1_0_0/FunctionsClient.sol";
import {FunctionsRequest} from "@chainlink/contracts/src/v0.8/functions/dev/v1_0_0/libraries/FunctionsRequest.sol";

contract WeatherFunctions is FunctionsClient {
    using FunctionsRequest for FunctionsRequest.Request;

    // State variables to store the last request ID, response, and error
    bytes32 public lastRequestId;
    bytes public lastResponse;
    bytes public lastError;

    struct RequestStatus {
        bool fulfilled; // whether the request has been successfully fulfilled
        bool exists; // whether a requestId exists
        bytes response;
        bytes err;
    }
    mapping(bytes32 => RequestStatus) public requests; /* requestId --> requestStatus */
     bytes32[] public requestIds;

    // Event to log responses
    event Response(
        bytes32 indexed requestId,
        string temperature,
        bytes response,
        bytes err
    );

    // Hardcoded for Sepolia
    // Supported networks https://docs.chain.link/chainlink-functions/supported-networks
    address router = 0xb83E47C2bC239B3bf370bc41e1459A34b41238D0;
    bytes32 donID =
        0x66756e2d657468657265756d2d7365706f6c69612d3100000000000000000000;

    //Callback gas limit
    uint32 gasLimit = 300000;

    // Your subscription ID.
    uint64 public subscriptionId;

    // JavaScript source code
    string public source =
        "const city = args[0];"
        "const apiResponse = await Functions.makeHttpRequest({"
        "url: `https://wttr.in/${city}?format=3&m`,"
        "responseType: 'text'"
        "});"
        "if (apiResponse.error) {"
        "throw Error('Request failed');"
        "}"
        "const { data } = apiResponse;"
        "return Functions.encodeString(data);";
    string public lastCity;
     string public lastTemperature;
    address public lastSender;

    struct CityStruct {
        address sender;
        uint timestamp;
        string name;
        string temperature;
    }
    CityStruct[] public cities;
    mapping(string => uint256) public cityIndex;
    mapping(bytes32 => string) public request_city; /* requestId --> city*/

    constructor(uint64 functionsSubscriptionId) FunctionsClient(router) {
        subscriptionId = functionsSubscriptionId;
     }

    function getTemperature(
        string memory _city
    ) external returns (bytes32 requestId) {

        string[] memory args = new string[](1);
        args[0] = _city;

        FunctionsRequest.Request memory req;
        req.initializeRequestForInlineJavaScript(source); // Initialize the request with JS code
        if (args.length > 0) req.setArgs(args); // Set the arguments for the request

        // Send the request and store the request ID
        lastRequestId = _sendRequest(
            req.encodeCBOR(),
            subscriptionId,
            gasLimit,
            donID
        );
        lastCity = _city;
        request_city[lastRequestId] = _city;

        CityStruct memory auxCityStruct = CityStruct({
            sender: msg.sender,
            timestamp: 0,
            name: _city,
            temperature: ""
         });
        cities.push(auxCityStruct);
        cityIndex[_city] = cities.length-1;

        requests[lastRequestId] = RequestStatus({
            exists: true,
            fulfilled: false,
            response: "",
            err: ""
        });
        requestIds.push(lastRequestId);

        return lastRequestId;
    }

    // Receive the weather in the city requested
    function fulfillRequest(
        bytes32 requestId,
        bytes memory response,
        bytes memory err
    ) internal override {
        require(requests[requestId].exists, "request not found");

        lastError = err;
        lastResponse = response;

        requests[requestId].fulfilled = true;
        requests[requestId].response = response;
        requests[requestId].err = err;

        string memory auxCity = request_city[requestId];
        lastTemperature = string(response);
        cities[cityIndex[auxCity]].temperature = lastTemperature;
        cities[cityIndex[auxCity]].timestamp = block.timestamp;

        // Emit an event to log the response
        emit Response(requestId, lastTemperature, lastResponse, lastError);
    }

	function getCity(string memory city) public view returns (CityStruct memory) {
    	return cities[cityIndex[city]];
	}

	function listAllCities() public view returns (CityStruct[] memory) {
    	return cities;
	}

    function listCities(uint start, uint end) public view returns (CityStruct[] memory) {
        if (end > cities.length)
            end = cities.length-1;
        require (start <= end, "start must <= end");
        uint cityCount = end - start + 1;
        CityStruct[] memory citiesAux = new CityStruct[](cityCount);

        for (uint i = start; i < (end + 1); i++) {
            citiesAux[i-start] = cities[i];
        }
        return citiesAux;
    }

}

```

Now navigate to the “SOLIDITY COMPILER” icon (\#1) and compile the `WeatherFunctions.sol` contract (\#2):

![](img/06/image13.png)

You will see a green check mark (\#1) once the contract is compiled successfully. Alternatively, you can check the “Auto compile” box (\#2) to have Remix auto-compile your contracts as you make changes:

![](img/06/image14.png)

Go to the “DEPLOY & RUN TRANSACTIONS” tab (\#1). Make sure your “ENVIRONMENT” is set to “Injected Provider \- MetaMask” (\#2) and that you are on the Sepolia network (`11155111`) (\#3):

![](img/06/image15.png)

To deploy your contract, navigate back to your [Functions Subscriptions dashboard](https://functions.chain.link/), check that your MetaMask wallet is connected to the page, and then copy your Subscription ID from the subscription setup you did earlier:

![](img/06/image16.png)

Navigate back to Remix, and paste in your Subscription ID (\#1) under the “DEPLOY” section. Then click the “transact” button (\#2) to deploy your contract:

![](img/06/image17.png)

MetaMask will pop up a second or two after you click “transact”. Then click the “Confirm” button on MetaMask:

![](img/06/image18.png)

Once the contract is deployed, you will see it under the “Deployed/Unpinned Contracts” section. This contract needs to be authorized as a Chainlink Functions Consumer that can use your Functions Subscription. To authorize it, first copy your contract address (\#1):![](img/06/image19.png)

Navigate back to your Functions Subscription dashboard.

## Adding a Consumer to Your Chainlink Functions Subscription

Back at your Functions Dashboard, click the "Add consumer" button:

![](img/06/image20.png)

Then paste in the address of your deployed `WeatherFunctions.sol` (\#1) and then click the blue “Add consumer” button (\#2):

![](img/06/image21.png)

MetaMask will pop up for you to confirm the transaction:

![](img/06/image22.png)

Click “Confirm,” and MetaMask will send that transaction to the Sepolia blockchain. Once MetaMask confirms that the transaction has been completed, click the “Close” button and refresh the Dashboard web page. You should now see your new consumer contract address\!

![](img/06/image23.png)

## Calling External APIs in the Smart Contract

Go back to the Remix IDE tab with our deployed contract `WeatherFunctions.sol` and click the dropdown arrow next to the deployed contract:

![](img/06/image24.png)

Next to the `getTemperature` function, click the dropdown arrow: ![](img/06/image25.png)

Fill in the `_city` argument as London (\#1), or maybe your next vacation city (your call), and then click the “transact” button (\#3). MetaMask will pop-up asking you to “Confirm” the transaction (\#3). **Important:** When putting in the City, be sure not to include any accidental spaces\!

![](img/06/image26.png)

After the transaction is complete, there are several read-only functions (the blue-green buttons visible in the Remix IDE) that will return information from your smart contract.

If you asked for the weather in London, the `lastTemperature` function is what you are looking for below. Click the `lastTemperature` function (\#1) and you will get the latest temperature reading from London, as returned by the weather API\! (\#2):

![](img/06/image27.png)

You can do this again with another city. Try Sao Paulo—the argument for `_city` (\#1). This is a separate invocation of Chainlink Functions, so you would do another transaction via MetaMask to see the weather data for Sao Paulo (\#2)\!

Click on the `listAllCities` function (\#3), which returns a tuple (a sequenced list) of your account address, each city’s temperature, and the names of the cities you have checked for.

If you followed this module exactly, it should show London and Sao Paulo:

![](img/06/image28.png)

# Chainlink Functions Playground

The Chainlink Functions Playground is a browser-based tool that enables developers to simulate Chainlink Functions without having to interact with a blockchain. It’s an easy, overhead-free way to test the custom JavaScript code that you want Chainlink Functions to execute. With Functions Playground, you can even call third-party public APIs\! This sandbox environment is the best way to experiment with Chainlink Functions without deploying a smart contract to a test network.

Key features of the Chainlink Functions Playground include:

- **Simulating Chainlink Functions**: Execute custom JavaScript code for Chainlink Functions directly in your web browser.
- **Real-Time Execution**: Run JavaScript source code and its provided arguments immediately—and then see the output within seconds. No need to wait for a blockchain to mine any blocks.
- **Calling APIs**: Quickly test API integrations, including those that make HTTP requests to external data sources—and then inspect the returned data to ensure your code works.
- **Output Visualization**: Get results from your Function execution in real-time, with a user-friendly interface showcasing both console logs and the final returned output. There’s no better way to debug and understand the execution flow so you can rapidly iterate on your code.

Overall, the Chainlink Functions Playground is a useful tool for developers to get hands-on experience with Chainlink Functions and test out different use cases before going onchain—significantly lowering the barrier to testing externally connected smart contracts.

## How To Use the Chainlink Functions Playground

Navigate to the [Functions Playground](https://functions.chain.link/playground/60f46de7-d42a-45d6-aade-e41a15160dbe) and you will see this page with a simple, pre-made example of a “Hello World” contract.

![](img/06/image29.png)

### **Inputs**

1. Your JavaScript Source code. This is self-explanatory.
2. Argument(s) to your JavaScript code. Arguments are labels that denote values that can change (aka variables). For now, there are none.
3. Secrets. Secrets—which include private data such as API passwords, credentials, and more— refer to sensitive data that you don’t want to share with the public. Chainlink Functions will “inject” these values into your JavaScript at the moment of code execution (i.e. at “runtime”).

When you are ready to run your code:

4. Click the “Run Code” button (\#4) at the bottom left
5. Your "Output" (\#5) will appear on the right-hand side. In this traditional example, you get the `string` back "Hello World\!"

## How To Simulate JavaScript Code Leveraging External APIs on the Chainlink Functions Playground

### **Star Wars Example**

Back in the Chainlink Functions Playground, click the drop-down menu on the upper right called “Fill with example code” (\#1), and then click the “Star Wars characters” example (\#2):

## ![](img/06/image30.png)

The following JavaScript source code will be loaded for your project (see image below):

1. The first argument is the `characterId`—a unique ID to identify one and only one Star Wars character. You can retrieve information about this character from the `args` array, a “global data variable” that gets injected into your JavaScript code dynamically at runtime. It is an array of all the dynamic data you supply to your code as arguments. More on that later\!
2. Then, a HTTP request is made to the URL: `https://swapi.info/api/people/${characterId}` using the Chainlink `Functions` library that is also injected into the source code at runtime.

![](img/06/image31.png)

Let's assume that your first argument (which gets assigned to `characterId` ) is `1`. If you go to [the link](https://swapi.info/api/people/$%7BcharacterId%7D/) in a new browser tab, the swapi.info API server will send you back the following information:

## ![](img/06/image32.png)

This has all the data about the Star Wars character with Id 1\. Swapi’s database has given Luke Skywalker the character Id 1\. If you change the `characterId` argument from `1` to `2` (and so on), you will get information on other Star Wars characters assigned that specific Id number..

Now back to the Functions Playground. Pass your argument to the source code using the text input boxes. Whatever value you put in the Argument box will be assigned to the variable `characterId` in the code\! Put `1` as shown in the image (\#1) and click the “Run Code” (\#2) blue button.

You will see the “Console log” and "Output" data on the right with all the information on Luke Skywalker:

![](img/06/image33.png)

To recap: By utilizing the Chainlink Functions Playground, you just verified your code works without needing to deploy a smart contract, interact with Chainlink Functions, or make a subscription.

Pretty neat, huh?

#

#

# The End

Ref:

- [https://blog.chain.link/introducing-chainlink-functions/](https://blog.chain.link/introducing-chainlink-functions/)
- [https://blog.chain.link/ways-to-use-chainlink-functions/](https://blog.chain.link/ways-to-use-chainlink-functions/)
- [https://www.youtube.com/watch?v=I-g1aaZ3_x4](https://www.youtube.com/watch?v=I-g1aaZ3_x4)
- [https://chain.link/functions](https://chain.link/functions)
- [https://usechainlinkfunctions.com/](https://usechainlinkfunctions.com/)
