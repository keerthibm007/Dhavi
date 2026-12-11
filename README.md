# Dhavi (eru-pulse)

The RBI issues digital currency. 
            |
Commercial banks distribute it to customers. 
            |
Customers transfer it to merchants. 
            |
Merchants can use it for further payments.


## Our problem statement:

Build a simulated Central Bank Digital Currency (CBDC) payment engine that supports:
1. secure digital token issuance
2. ownership transfers
3. programmable spending restrictions
4. offline transaction exchange
5. centralized reconciliation

However, our system should support three additional capabilities:
- Programmable money: tokens can have spending restrictions and expiry dates.
- Offline payments: customers can transfer tokens without internet connectivity, then synchronize later.
- Double-spending prevention: the same digital token must not be successfully spent twice.

## Identify the actors in our system

An actor is an entity that interacts with our application.
We will have five primary actors.

1. Simulated RBI
The central issuer of digital currency.
Issues tokens, maintains issuer records and authorizes banks.

2. Commercial Bank
Distributes and manages digital currency for customers.
Creates wallets, manages users and handles custody in our simulation.

3. Customer
Owns and spends digital rupees.
Checks balance, transfers tokens and makes offline payments.

4. Merchant
Accepts digital currency.
Generates payment QR codes and receives payments.

5. System Administrator
Monitors and manages the simulated environment.
Reviews transactions, audit logs and reconciliation failures.

## Functional requirements (FR)

### FR-01: Bank and wallet management
* Create simulated banks.
* Register customers and merchants.
* Create digital wallets.
* Associate wallets with their respective banks.
* Authenticate users before allowing wallet operations.
  Example:
    Rahul registers with Bank A and gets a digital rupee wallet.

### FR-02: Digital currency issuance

The simulated RBI should be able to:
* Authorize a participating bank.
* Mint digital tokens.
* Assign unique serial numbers to tokens.
* Transfer issued tokens to a bank.
* Maintain issuance records.
  Example:
     RBI issues ₹1,00,000 to Bank A.

### FR-03: Token management

Our system should support:
* Token ownership.
* Token transfer.
* Token splitting.
* Token merging.
* Token status management.
* Token history and lineage.
  Example:
    Rahul owns a ₹500 token and wants to pay ₹200.
    Our system splits it into ₹200 and ₹300 outputs, preserving the original token's history.

### FR-04: Payment processing

A customer should be able to:
* Select a recipient.
* Enter an amount.
* Initiate a payment.
* Validate token ownership.
* Validate spending conditions.
* Process the transfer.
* Receive a transaction confirmation.

###    FR-05: Programmable money

The system should support rules such as:
* Rule	                 Example
* Merchant restriction	 Only fuel merchants
* Expiry	             Valid until 31 January
* Spending  limit        Maximum ₹500 per transaction
* Merchant category	     Healthcare only
* Tax split	             18% allocated to a simulated tax wallet

One important design decision: these rules must be validated by the backend, not trusted just because the client says they are valid.

### FR-06: Offline payments
* Generate a locally verifiable payment packet.
* Sign the packet using cryptographic keys.
* Transfer the packet using QR codes.
* Store transactions locally when offline.
* Synchronize transactions when connectivity returns.
* Reconcile duplicate or conflicting spends.

###   FR-07: Transaction security
* Prevent unauthorized transfers.
* Prevent duplicate requests.
* Prevent online double spending.
* Detect offline conflicting spends.
* Maintain immutable transaction history.
* Validate digital signatures.

###   FR-08: Audit and monitoring
* Record all token issuance and transfers.
* Maintain transaction status.
* Track failed payments.
* Provide transaction history.
* Monitor reconciliation failures.


