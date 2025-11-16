## Introduction
The traditional banking had existed a very long time before the creation of the blockchain technology.
The traditional system though being upgraded through the years seem to not be able to ever drop a major "flaw", Centralization.
In this case the blockchain was first proposed by the anonynomous entity, Satoshi Nakamoto in 2008(BTC blockchain). It was then launched in 2009. The more flexible and adopted blockchain, Ethereum was proposed by Buterin in 2013 and officially launched in 2015.

# Keeping Records
The traditional method of recording transactions and state of accounts using a double ledger system where there are both credit and debit entries and for each transaction corresponding entries are entered for both part of the ledger. For example when you made a transfer of $500 out of your account to someone else. Your account double ledger, on the side of debit shows $500 and on the side of credit shows -$500. This dual ledger was not always used but was introduced in time to increase accuracy of records.

Unlike the traditional way of keeping records, the blockchain uses a more sophisticated yet simple enough way of keeping record. Thus method differs from blockchain to blockchain as while the adopt either BTC or ETH foundational system there are also customizations to up scale in specific areas such as consensus algorithms and privacy systems. 
-The BTC blockchain uses UTXOs(Unspent Transactions Output). In this way the balance of an account is actually a representation of the sum UTXOs the sender has. Regard UTXOs as dollar bills, the balance of a sender is the sum of these dollar bills. When you make a transaction. The system checks the amount you want to send and checks if you sum of UTXOs > this amount. If it is, it goes on to make the transaction but then if the total sum of the input UTXOs is greater than the amount I want to send to the recipient minus the miner's fee(gas fee) then new UTXOs(change) will be created and returned to me. This change is gotten by Total input UTXOs in a tnx - amount sent - gas fees.
-The Eth blockchain is quite different as it uses the account system which allows for contracts and programmability on the blockchain. When a transcation is made it has a nonce, this nonce has to correspond with the account's current nonce for it to be valid as well as the account's balance has to be sufficient. The miner(verifier) does this by looking up the account from the reference tnx in the global state(where all account state: balance and nonces are recorded and updated with each block).

# Control
The traditional system of finance has banks and other financial institutions: there are both private financial institutions and government-owned financial institutions. In this institutions, while processes are usually automated to increase effectiveness and prevent human error, control still lies in the hand of certain positions and even if it is under surveillance; manual tampering is still possible.

As for the blockchain system, in this aspect is especially what makes it sorted as it is decentralized, leaving control for no entity. It is nearly impossible for manual tampering of the blockchain as the whole process is now bared open. This concept in blockchain technology is known as Governance or Consensus Mechanism. Each block of transactions that is verified by a miner is first proposed and other miners have to verify it before it is added to the blockchain.

# State
The system maintains the state of account through constant update after transactions. The banking system using a computerized system to avoid human errors(TPS). This is how the integrity of the system is kept.
In the blockchain sytem, the state is unique to blockchains like ethereum and similar ones using the account system as with each block that is added to the blockchain, the global state is updated(Every single account in the blockchain is updated).

# Conclusion
The blockchain system is adopted especially because of its immutabilty and strong prevention of repeated transfers. 

