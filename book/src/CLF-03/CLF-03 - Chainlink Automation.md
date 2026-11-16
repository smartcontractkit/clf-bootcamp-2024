# CLF-03 - Chainlink Automation

# **Chainlink Automation**

Chainlink Automation is a decentralized service that automatically executes smart contract functions based on predefined conditions or at specific intervals.

As we’ve seen, smart contracts are incredibly powerful. But they cannot do everything on their own. They need to be triggered… enter Chainlink Automation.

Imagine your smart contract as a toy robot. It can do different tasks, but it needs someone to press buttons on its controller to make it work. Manually pressing buttons all the time is tiring and an unreliable way to ensure the robot is doing what it needs to at the right time.

Chainlink Automation is like a helper for the robot. It watches for specific triggers or waits for a particular time in the day. When those triggers occur or the specific time comes, Chainlink Automation automatically presses the robot’s buttons for you. It never gets tired, never forgets, and can watch for many different things simultaneously.

## **Types of Automation**

Chainlink Automation can be triggered via three different mechanisms:

* **Time-based triggers:**  
  Time-based triggers execute an existing external function in your smart contract using a schedule based on a cron expression.  
* **Custom logic triggers**:  
  Custom logic triggers use logic stored in a smart contract with an AutomationCompatableInterface interface. We’ll learn more about this shortly.  
* **Log trigger**:  
  Log triggers track onchain events that are often emitted from a smart contract. When they are, Chainlink Automation will run the associated function.

Let’s look at how to use each of these with a few short examples.

## **Time-Based Automation**

Time-based automation enables you to automate any function in an existing smart contract that is externally callable. For this exercise, we will deploy a contract on Ethereum Sepolia. The contract will be a basic counter contract with one function: **count**.

### **Deploying a Basic Counter Contract**

Navigate to [http://remix.ethereum.org](http://remix.ethereum.org) and create a contract named **TimeBased.sol**

![](img/03/image1.png)

Use the following code to create a smart contract that will enable us to count.

```solidity
// SPDX-License-Identifier: MIT  
pragma solidity ^0.8.0;

contract TimeBased {  
    uint256 public counter;

    function count() public {  
        counter += 1;  
    }  
}
```
Deploy this contract to Sepolia.

![](img/03/image2.png)

Once the contract is deployed, we can interact with it via Remix. If we check the value of the counter, it will show 0. Once we interact with the **count()** function, the value will change to 1 the next time we check.

![](img/03/image3.png)

Before we continue, let’s verify our contract on [etherscan](https://sepolia.etherscan.io/).

Search for your contract address, then head to the contract tab and click **Verify** and **Publish**.

![](img/03/image4.png)

Fill in the values for your contract. The compiler version can be found on the Solidity compiler tab in Remix.

![](img/03/image5.png)

![](img/03/image6.png)

On the next screen, paste in the code for the contract and click **verify**.

When you return to the contract on Etherscan, you should now see a green checkmark next to it and be able to interact with it.

![](img/03/image7.png)

### **Creating a Time-Based Automation**

Now that we’ve deployed our smart contract and verified it, let’s head to the [Chainlink Automation App](https://automation.chain.link) and create the automation to enable automatic counting.

Select **Register new Upkeep** and **Time-based** trigger.

![](img/03/image8.png)

![](img/03/image9.png)

Then, enter the contract address. In this example, our contract has been verified, meaning Chainlink Automation can fetch the ABI. If you have a contract that has yet to be verified, you can provide the ABI.

![](img/03/image10.png)

Select the **count** function we want to execute and click next.

Now, we must decide when we want the function to run. In this example, we’ll have it run every five minutes or */5 * * * *

Cron schedules are based on five values: minute, hour, day of the month, and day of the week.

Each field is represented by a number (or a special character):

1. Minute: 0-59  
2. Hour: 0-23 (0 = midnight)  
3. Day of month: 1-31  
4. Month: 1-12 (or names, like Jan, Feb)  
5. Day of week: 0-7 (0 or 7 = Sunday, or names like Sun, Mon)

Special characters:

* `*` means "every" (every minute, every hour, etc.)  
* `,` lets you list multiple values (e.g., 1,3,5)  
* `-` specifies a range (e.g., 1-5)  
* `/` allows you to specify step values (e.g., */5 for "every 5 units")

Examples:

1. `30 2 * * *`: Run at 2:30 AM every day  
2. `0 */2 * * *`: Run every 2 hours  
3. `0 9-17 * * 1-5`: Run every hour from 9 AM to 5 PM, Monday to Friday  
4. `*/15 * * * *`: Run every 15 minutes  
5. `0 0 1,15 * *`: Run at midnight on the 1st and 15th of each month

Select your schedule and click **next**.

Fill in a name for the upkeep, like **TimeBased Counter**, and a starting amount for the LINK balance used to pay for Chainlink Automation jobs. In this example, 5 LINK should be more than enough.

![](img/03/image11.png)

Click **Register Upkeep** and approve the transactions to deploy the CRON job contract, request time-based upkeep registration, and sign the message. Once this is complete, you should see that your registration request was successful, and you can then view your upkeep.

The upkeep page provides a quick overview that shows the upkeep status, such as when the upkeep was last run, the current balance of LINK, and how much LINK has been spent.

![](img/03/image12.png)

The details section will also give you all the information about the upkeep, including when it will run next and what function it will call.

![](img/03/image13.png)

The history section shows the history of the upkeep—making it a useful tool for verifying whether an upkeep has been completed. Once five minutes have passed, you should be able to refresh the page and see that the upkeep has been completed.

![](img/03/image14.png)

If you head back to Etherscan, you can see the value of Counter has increased on its own. The upkeep will continue until it either runs out of LINK or is paused.

![](img/03/image15.png)

## **Custom Logic**

Custom logic upkeeps enable you to encode logic within a smart contract that specifies when an upkeep should be run. In this example, we will create a time-based automation trigger for a counter function like the above example but implement it using custom logic. Automating based on time in this example is for illustrative purposes. The root of custom logic is the boolean value that is returned. If the value is true, then the upkeep will run.

We’ll start by creating a new file in Remix named **CustomLogic.sol** with the following content:
```solidity
// SPDX-License-Identifier: MIT  
pragma solidity 0.8.19;

import {AutomationCompatibleInterface} from "@chainlink/contracts/src/v0.8/automation/AutomationCompatible.sol";

contract CustomLogic is AutomationCompatibleInterface {

    uint256 public counter;  
    uint256 public immutable interval;  
    uint256 public lastTimeStamp;

    constructor(uint256 updateInterval) {  
        interval = updateInterval;  
        lastTimeStamp = block.timestamp;

        counter = 0;  
    }

    function checkUpkeep(  
        bytes calldata /* checkData */  
    )  
        external  
        view  
        override  
        returns (bool upkeepNeeded, bytes memory)  
    {  
        upkeepNeeded = (block.timestamp - lastTimeStamp) > interval;  
    }

    function performUpkeep(bytes calldata) external override {  
        if ((block.timestamp - lastTimeStamp) > interval) {  
            lastTimeStamp = block.timestamp;  
            counter = counter + 1;  
        }  
    }  
}
```
This will enable us to set an interval for updates on deployment. The interval will be based on seconds. We will set the interval to **300** or five minutes when we deploy this contract.

Deploy the contract to Sepolia with the value of **300.**

![](img/03/image16.png)

Once the contract is deployed, you can verify it on Etherscan using the process outlined in the Time-based automation section. One note: we imported contracts, which means when you copy the contract, you’ll need to flatten the file first. You can do this through the File Explorer in Remix. This will create a new flattened version of the file with all the imported code. If you choose to do that, you must copy this flattened code for verification on Etherscan.

![](img/03/image17.png)

![](img/03/image18.png)

Once five minutes have passed, **checkUpkeep** should return **true**. This indicates that the automation system should run **performUpkeep**. The **checkUpkeep** and **performUpkeep** functions require an input of an empty **bytes[]** array for our contract.

![](img/03/image19.png)

With the contract deployed, we can head to the [Chainlink Automation App](https://automation.chain.link) and create the automation job to enable automatic counting.

This time, we’ll select **Custom Logic** and enter the address of our deployed contract.

![](img/03/image20.png)

If you didn’t verify your contract, you’ll see a warning like this, indicating that the system isn’t sure that the contract is Automation-compatible.

![](img/03/image21.png)

Select next, give the upkeep a name like ‘Custom Logic,’ and provide a starting balance of 5 LINK.

![](img/03/image22.png)

Confirm the registration request and sign the message to verify your ownership of the upkeep.

The upkeep page provides a quick overview that shows the upkeep status, such as when it was last run, the current balance of LINK, and how much LINK has been spent.

![](img/03/image23.png)

The details section gives you all the information about the upkeep, such as when it will run next and what function it will call.

![](img/03/image24.png)

The history section shows the history of the upkeep, including every time it’s run. Once five minutes have passed, you should be able to refresh the page and see that the upkeep has been completed.

![](img/03/image25.png)

If you head back to Remix, you can see the value of Counter has increased on its own. The upkeep will continue until it runs out of LINK or is paused.

![](img/03/image26.png)

## **Log Trigger**

Using log triggers with automation enables you to call smart contract functions based on actions that occur onchain. When a smart contract emits a log or event, Chainlink Automation can trigger a function in the smart contract. We’ll be building two different smart contracts to demonstrate this functionality. The first will be a contract that emits events when a function is called. The second will be the first contract that we deployed in this section with the simple count function.

### **Deploying an event contract**

Navigate to [http://remix.ethereum.org](http://remix.ethereum.org) and create a contract named **EventEmitter.sol**

![](img/03/image27.png)

Use the following code to create a smart contract that will enable us to count.
```solidity
// SPDX-License-Identifier: MIT  
pragma solidity 0.8.19;

contract EventEmitter {  
    event WantsToCount(address indexed msgSender);

    constructor() {}

    function emitCountLog() public {  
        emit WantsToCount(msg.sender);  
    }  
}
```
Deploy this contract to Sepolia.

![](img/03/image28.png)

Once the contract is deployed, we can interact with it via Remix. If we click **emitCountLog()** and confirm the transaction, it will emit an event **WantsToCount**.

![](img/03/image29.png)

Before we continue, let’s verify our contract on [Etherscan](https://sepolia.etherscan.io/).

Search for your contract address, and then head to the contract tab to verify the contract as before.

![](img/03/image4.png)

Fill in the values for your contract. The compiler version can be found on the Solidity compiler tab in Remix.

![](img/03/image5.png)

![](img/03/image6.png)

On the next screen, paste in the code for the contract and click verify.

When you return to the contract on etherscan you should see a green checkmark next to it and be able to interact with it.

![](img/03/image30.png)

If we go to the Events tab, we should see the log from our earlier emitCountLog() call.

![](img/03/image31.png)

### **Deploying a Basic Counter Contract**

Navigate to [http://remix.ethereum.org](http://remix.ethereum.org) and create a contract named **LogTrigger.sol**

![](img/03/image32.png)

Use the following code to create a smart contract that will enable us to count.
```solidity
// SPDX-License-Identifier: MIT  
pragma solidity 0.8.19;

struct Log {  
    uint256 index; // Index of the log in the block  
    uint256 timestamp; // Timestamp of the block containing the log  
    bytes32 txHash; // Hash of the transaction containing the log  
    uint256 blockNumber; // Number of the block containing the log  
    bytes32 blockHash; // Hash of the block containing the log  
    address source; // Address of the contract that emitted the log  
    bytes32[] topics; // Indexed topics of the log  
    bytes data; // Data of the log  
}

interface ILogAutomation {  
    function checkLog(  
        Log calldata log,  
        bytes memory checkData  
    ) external returns (bool upkeepNeeded, bytes memory performData);

    function performUpkeep(bytes calldata performData) external;  
}

contract LogTrigger is ILogAutomation {  
    event CountedBy(address indexed msgSender);

    uint256 public counted = 0;

    constructor() {}

    function checkLog(  
        Log calldata log,  
        bytes memory  
    ) external pure returns (bool upkeepNeeded, bytes memory performData) {  
        upkeepNeeded = true;  
        address logSender = bytes32ToAddress(log.topics[1]);  
        performData = abi.encode(logSender);  
    }

    function performUpkeep(bytes calldata performData) external override {  
        counted += 1;  
        address logSender = abi.decode(performData, (address));  
        emit CountedBy(logSender);  
    }

    function bytes32ToAddress(bytes32 _address) public pure returns (address) {  
        return address(uint160(uint256(_address)));  
    }  
}
```
Deploy this contract to Sepolia.

![](img/03/image33.png)

Once the contract is deployed, we can interact with it via Remix. If we check the value of the counted it will show 0.

![](img/03/image34.png)

At this point, we can verify the contract on Etherscan, but it isn’t required.

### **Creating a Log Trigger Automation**

Now that we’ve deployed our smart contract and verified it, let’s head to the [Chainlink Automation App](https://automation.chain.link) and create the automation to enable automatic counting.

Select **Register new Upkeep** and **Log trigger**.

![](img/03/image35.png)

Enter the address of the **LogTrigger** contract as the ***Contract to automate***.

![](img/03/image36.png)

The **EventEmitter** contract will emit the log, and we will select the **Count log** as the emitted log.

![](img/03/image37.png)

![](img/03/image38.png)

Name your upkeep and fund it with LINK.

![](img/03/image39.png)

Submit the registration request and sign the message to verify ownership. Your automation is now created. Return to remix and interact with the **emitCountLog** function in the **EventEmitter** contract.

![](img/03/image40.png)

Once this transaction is complete, you should see the perform upkeep in the history section of your upkeep.

![](img/03/image41.png)

If you check the counted value in the **LogTrigger** contract, you’ll find that it has increased by 1. Congratulations! You’ve automated a contract’s function via log triggers.