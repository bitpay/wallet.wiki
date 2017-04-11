- [How do I get access to my wallet in case of loss?](#how-do-i-get-access-to-my-wallet-in-case-of-loss)                
- [Why do I get "_Amount below minimum allowed_" error?](#why-do-i-get-_amount-below-minimum-allowed_-error)            
- [Why my address keeps changing?](#why-my-address-keeps-changing)                                                      
- [Do I still own old addresses?](#do-i-still-own-old-addresses)                                                        
- [Why creating a transaction proposal lock my balance and is significantly higher than the proposal amount?](#why-creating-a-transaction-proposal-lock-my-balance-and-is-significantly-higher-than-the-proposal-amount)
- [Copay requires high fees for low amounts transactions?](#copay-requires-high-fees-for-low-amounts-transactions)      
- [I always get "Insufficient funds for fee" when trying to send?](#i-always-get-insufficient-funds-for-fee-when-trying-to-send)
- [I forgot my wallet spending password. Is there a method to reset it?](#i-forgot-my-wallet-spending-password-is-there-a-method-to-reset-it)
- [Can a transaction be reversed?](#can-a-transaction-be-reversed)                                                      
- [If copay.io disappears. Is there a procedure to recover my funds?](#if-copayio-disappears-is-there-a-procedure-to-recover-my-funds)
- [How to install Copay wallet in linux?](#how-to-install-copay-wallet-in-linux)                                        
- [Transaction History: "clear cache"?](#transaction-history-clear-cache)


***


### How do I get access to my wallet in case of loss? 

You need your wallet backup. You should go to : 
Add Wallet > Import Wallet > Wallet Recovery Phrase and write down your 12 words backup.
Or Add Wallet > Import Wallet > File/Text Backup and upload the backup in case you have file/text backup. 

### Why do I get "_Amount below minimum allowed_" error?

The minimum amount Copay allows for a transaction is 50 bits or 0.00005 BTC. This limit ensures your transactions always get relayed by nodes in the network.

### Why my address keeps changing?

**To protect your privacy new addresses are generated automatically once you use them**. Doing so allows you to isolate each of your transactions in such a way that it is not possible to associate them all together. When addresses are re-used, they allow others to much more easily and reliably determine that the address being reused is yours. People who send you money cannot see what other Bitcoin addresses you own and what you do with them. All bitcoin transactions are public, traceable, and permanently stored in the Bitcoin network. For these reasons, Bitcoin addresses should only be used once and users must be careful not to disclose their addresses.

### Do I still own old addresses?

**Yes**. Funds sent to old addresses will still reflect in your Copay balance. Although not recommended, you can reuse old addresses to manage funds in your Copay wallet. At any time you can get a list of previous addresses in your wallet in the advanced preferences tab.

### Why creating a transaction proposal lock my balance and is significantly higher than the proposal amount?

Because it locks the inputs which usually do not exactly match the output amounts. For example, if the input is worth 50 BTC but you only want to send 25 BTC, Bitcoin will create two outputs worth 25 BTC one to the destination, and one back to you ( change ). Then 50 BTC gets locked until the transaction is broadcasted.

### Copay requires high fees for low amounts transactions?

There is not an issue there. The parameter used for the fee calculation is the TX size, not the output amount. So, this could happen when you have many small inputs in your wallet, so you need to use all (or most) of them to build the transaction and your fee will be increase significantly. For a more detailed explanation check this contributor comment: https://github.com/bitpay/copay/issues/5164#issuecomment-265569494. This could be useful too: https://github.com/bitpay/copay/issues/4803#issuecomment-254496226.

### I always get "Insufficient funds for fee" when trying to send?

This happens when you have insufficient funds to pay the fee amount of the transaction you are trying to send.
It could be possible that you have a ton of very small inputs that are no economical worthy to send (check: https://github.com/bitpay/copay/wiki/COPAY---FAQ#copay-requires-high-fees-for-low-amounts-transactions). You can get an idea of your "usable" balance by trying to send all (using the send all feature) funds to other wallet.  

### I forgot my wallet spending password. Is there a method to reset it?

There is no way to reset the spending password. However, as the spending password is only stored in the client you could delete your encrypted wallet and import it with the 12 words backup.

### Can a transaction be reversed?

No, a bitcoin transaction which has already been broadcast to the network cannot be reversed. There is nothing that Copay could do in this case.

### If copay.io disappears. Is there a procedure to recover my funds?

It is possible to recover funds from a Copay Wallet without using Copay or the Wallet Service, check the [Copay Recovery Tool](https://bitpay.github.io/copay-recovery) - [GitHub](https://github.com/bitpay/copay-recovery). All you need is File/Text Backup or Wallet Recovery Phrase (12 words).

### How to install Copay wallet in linux?

Download Copay linux version and extract the contents of the zip file to a new folder.
Open terminal->Go to your newly created folder-> and run this command: `./Copay`

### Transaction History: "clear cache"?

The transaction history and every new incoming transaction are cached in the app. This feature clean this up and synchronizes again from the server.
