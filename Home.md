## Charity Donation Tracking System
### Design and Architecture
There are two main components in our Dapp:
- **Smart Contract**: The smart contract is written in Solidity and is deployed to the Sepolia testnet. The smart contract is responsible for managing the donation campaigns and donations.
- **Frontend**: The frontend is a simple web application that allows users to interact with the smart contract. The frontend is built using React.js and interacts with the smart contract using Web3.js.

The figure 1 below shows the architecture of our DApp:
![capstone project-smartcontract final presentation drawio](https://github.com/user-attachments/assets/3d820887-2a92-4ef9-95a4-cfbb0ce0ad24)


Users first connect their Metamask wallet to the DApp. Then, they can create a new donation campaign or donate to an existing campaign.
The frontend interacts with the deployed smart contract on the Sepolia testnet using Web3.js, which communicates with the Ethereum blockchain through the Infura node provider and the Metamask wallet.

The figure 2 outlines the process of our Dapp, there are three roles involved:
- The beneficiary, who creates campaigns to raise funds.
- The donor, who donates funds to the campaigns.
- The organization beneficiary, who receives the funds from the campaigns.
![caption project - presentation-2024-11-27-042402](https://github.com/user-attachments/assets/03ae2d5e-7076-441e-ab60-c7c1d8340da9)


### Implementation

#### Smart Contract
The smart contract is implemented in Solidity and is deployed to the Sepolia testnet. The smart contract has the following functionalities:
- **createCampaign**: Allows the beneficiary to create a new donation campaign.
- **donate**: Allows the donor to donate funds to a specific campaign.
- **withdrawFunds**: Allows the organization beneficiary to withdraw the funds from a campaign, once the goal is reached.
- **getAllCampaigns**: Returns all the donation campaigns created by the beneficiary.
- **getCampaignContributions**: Returns all the contributions made to a specific campaign, enabling transparency.

To ensure the security and integrity when transferring USDC tokens, we used the OpenZeppelin ERC20 library to interact with the USDC smart contract.
You can find the smart contract code at this github repository: [https://github.com/CCBC2024/ccmp-606-smart-contract](https://github.com/CCBC2024/ccmp-606-smart-contract)

#### Frontend
The frontend is a simple web application built using React.js. The frontend has the following features:
- **Connect Wallet**: Allows users to connect their Metamask wallet to the Dapp. Currently, we only support the Metamask wallet on Desktop. In the future, we will add support for mobile wallets.
- **Create Campaign**: Allows the beneficiary to create a new donation campaign by providing the campaign name, organization beneficiary address, and the goal amount.
- **Donate**: Allows the donor to donate funds to a specific. Currently, we only allow 1 USDC donation per transaction. In the future, we will allow donors specify the amount they want to donate.
- **Withdraw Funds**: Allows the organization beneficiary to withdraw the funds from a campaign, once the goal is reached.
- **List All Campaigns**: Displays all the donation campaigns created by the beneficiary.
- **View Campaign Contributions**: Displays all the contributions made to a specific campaign, enabling transparency.
- **USDC/USD Conversion**: We used the Oracle Data Feeds smart contract to get the USDC/USD conversion rate. This allows beneficiaries see the real-time goal amount in USD when creating a new campaign.

### Testing and Results
#### Smart Contract
The figure 3 shows the smart contract is compiled successfully in the terminal using the `truffle compile` command.

![img_1](https://github.com/user-attachments/assets/7f81c121-f552-4a7d-95a4-29ba17e1d933)

The figure 4 illustrates the smart contract is tested successfully in the terminal using the `truffle test --network sepolia` command.

![img_2](https://github.com/user-attachments/assets/0f6db6e3-1628-42f1-8dda-f9cfc6451e68)

The figure 5 demonstrates the smart contract is deployed successfully in the terminal using the `truffle migrate --network sepolia` command.

![img_3](https://github.com/user-attachments/assets/92b1b433-6a91-4abf-a020-cb1784fce04a)

The smart contract is deployed to the Sepolia testnet and is ready to be used by the frontend.
The address of the deployed smart contract is `0x9bCFA68712DE583A986c5f2155d532C2a40AEBdE`.

#### Frontend
We have deployed the frontend to Vercel, so it is accessible at the following URL: [https://ccbc2024.vercel.app/](https://ccbc2024.vercel.app/).
Now we will test the frontend functionalities.

First, we need to connect our Metamask wallet to the Dapp by clicking the `Connect to MetaMask` button.

![img_4](https://github.com/user-attachments/assets/5e6200db-ac51-4c16-8787-4a891748d1dd)

Then, we can create a new donation campaign by providing the campaign name, organization beneficiary address, and the 1 USDC goal amount.

![img_5](https://github.com/user-attachments/assets/2e2ee77c-0afd-4dd4-9484-da3f7905fd1b)

As you can see in the figure 7, the goal input field is automatically updated to show the real-time goal amount in USD using the Oracle Data Feeds smart contract.
1 USDC now equals 0.99995119 USD.

After creating the campaign, we can see the campaign details in the `List of Campaigns` section.

![img_6](https://github.com/user-attachments/assets/e23b0d40-3dae-4f25-9730-0fb1e131c85a)

Next, we can donate 1 USDC to the campaign by clicking the `Donate 1 USDC` button.
We need give the permission to the USDC smart contract to spend our USDC tokens. 
We click the `Next` button then the `Approve` button on the Metamask wallet to approve the USDC token transfer.

![img_7](https://github.com/user-attachments/assets/957e9a6c-090d-442e-abf9-aeeb7d969f78)

![img_8](https://github.com/user-attachments/assets/ba2b47f8-7ab4-416c-964b-37712dc37f09)

After that, we click the `Confirm` button on the Metamask wallet to confirm the donation transaction.

![img_9](https://github.com/user-attachments/assets/f84b2aef-5dbe-4cef-83ba-7783faaf5189)

When the donation is successful, we can see the donation details in the `Contributions` section.

![img_10](https://github.com/user-attachments/assets/fc92ed60-36a7-4f08-9a29-ed458515475d)

The campaign goal is reached, so the organization beneficiary can withdraw the funds by clicking the `Withdraw Funds` button.
We click the `Confirm` button on the Metamask wallet to confirm the withdrawal transaction. The organization beneficiary will receive 1 USDC for the successful withdrawal.

![img_11](https://github.com/user-attachments/assets/62207afa-3107-4ea7-86b9-08776607c84d)

The withdrawal is successful, and the funds are transferred to the organization beneficiary. The campaign is completed.

<img width="378" alt="image" src="https://github.com/user-attachments/assets/9f7dcc3a-75c6-41f8-9945-733fad64595e">

Occasionally, when you donate to a campaign, you will see the error message `Transaction failed: execution reverted: ERC20: transfer amount exceeds allowance`.
This error occurs when you spend more USDC tokens than the approved amount. You just need close the alert and try donating again.

![img_12](https://github.com/user-attachments/assets/5b721ff9-74a0-4200-bb93-ee6f5d26c855)


So far, we have tested the functionalities of the frontend successfully. The integration between the frontend and the smart contract is working as expected.

### Conclusion
To sum up, we have successfully implemented a charity donation system using a smart contract deployed to the Sepolia testnet and a frontend web application.
The smart contract allows beneficiaries to create donation campaigns, donors to donate funds to the campaigns, and organization beneficiaries to withdraw the funds once the goal is reached.
The frontend provides a user-friendly interface for users to interact with the smart contract and view the donation campaigns and contributions.
The Dapp is fully functional and ready to be used by beneficiaries, donors, and organization beneficiaries.
In the future, we will add more features to the Dapp, such as allowing donors to specify the amount they want to donate and supporting mobile wallets.
We are looking forward to receiving feedback from you. Thank you for your time and consideration.

### References
- [OpenZeppelin ERC20 Library](https://docs.openzeppelin.com/contracts/4.x/erc20)
- [Oracle Data Feeds Smart Contract](https://docs.chain.link/docs/using-chainlink-reference-contracts)

### Figures
Figure 1: Architecture of the charity donation system.

Figure 2: Process of the charity donation system.

Figure 3: Smart contract is compiled successfully.

Figure 4: Smart contract is tested successfully.

Figure 5: Smart contract is deployed successfully.

Figure 6: Connect Metamask wallet to the DApp button.

Figure 7: Create a new donation campaign form.

Figure 8: Created campaign appears in the list of campaigns.

Figure 9: Wallet approval for USDC token transfer (1).

Figure 10: Wallet approval for USDC token transfer (2).

Figure 11: Donation transaction confirmation.

Figure 12: Goal reached after donation.

Figure 13: Withdraw funds button.

Figure 14: Withdrawal transaction confirmation.

Figure 15: Campaign completed successfully.

Figure 16: Error message when spending more USDC tokens than approved.