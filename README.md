<!-- <p align="center">
<img src="images/agriculture.jpg" alt="Overview" border="0">
</p> -->

# DeFi Lending Platform

A decentralized peer-to-peer lending platform that enables farmers and workers to access microfinanced loans without traditional banking intermediaries. Borrowers create loan requests with collateral, lenders compete with interest rate offers, and smart contracts automatically handle fund transfers and repayments.

## Demonstration

Watch our DApp in action: [Demo Video](https://drive.google.com/file/d/1Nl1A1M9tSSSCcvrRiWKAgZ-b1Ne3qDAM/view?usp=sharing)

## Features

* **Create Loan Proposals** - Borrowers submit requests with desired amount, repayment timeline, and digital collateral documentation
* **Competitive Lending** - Multiple lenders review proposals and submit offers with their preferred interest rates
* **Borrower Choice** - Borrowers compare offers and select the most favorable terms
* **Secure Collateral Storage** - Documents stored using IPFS (decentralized file storage) with unique content IDs for verification
* **Automated Transactions** - Smart contracts handle fund transfers automatically when borrowers accept lender offers
* **Flexible Repayment** - Borrowers can repay anytime before the due date with interest calculated based on loan duration
* **Automatic Enforcement** - If repayment deadline passes, collateral access is automatically revoked and can be auctioned

> **Note:** Generate your collateral file CID [here](https://www.dreamlink.cloud/) before submitting it as mortgage documentation.

## How It Works

<p align="center">
<img src="images/overview.png" alt="Project Design" border="0">
</p>

The platform operates through a simple workflow:

1. **Loan Request** - Borrower submits proposal with amount, timeline, and collateral
2. **Lender Proposals** - Multiple lenders review and submit competitive offers
3. **Selection** - Borrower evaluates and picks the best terms
4. **Verification** - Selected lender reviews collateral documentation
5. **Transfer** - Funds automatically disbursed via smart contract
6. **Repayment** - Borrower repays loan with calculated interest

**Built with:** Ethereum blockchain for decentralized transactions, Solidity smart contracts for autonomous execution, IPFS for secure document storage, Web3.js for blockchain interaction, MetaMask for wallet management, Truffle framework for development, and Ganache for local testing.

## Project Goals

* **Financial Inclusion** - Provide accessible microfinance to underbanked populations excluded from traditional banking systems
* **Fair Market Rates** - Enable competitive interest rates through marketplace dynamics where lenders compete for borrowers
* **Transparency** - Eliminate predatory lending practices with clear, automated terms enforced by smart contracts
* **Community Accountability** - Build trust through collateral requirements and social accountability mechanisms

## Local Setup

> **Pre-Requisites:**
> - Ganache
> - MetaMask
> - Truffle

1. Clone the repository
   ```sh
   git clone https://gitlab.com/DASS2k22/DASS2K22-Team-8.git
   ```

2. Open Ganache to run your local blockchain

3. Build and test your smart contracts
   ```sh
   truffle migrate --reset
   truffle test
   ```

4. Update `config.js` in the frontend directory using the contract ABI and address from the build files

5. Run on your local host and connect your MetaMask wallet to perform transactions
