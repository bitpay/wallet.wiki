Copay Known issues
==================


Peer Trust
----------

    Currently, no checks are done related the authenticity of the peer action like
    'seen, created, or rejected' at Transaction Proposal. So, it could be possible
    that a malicious peer, participant on certain wallet, forge an action from and
    other peer.
    Related issue:
    https://github.com/bitpay/copay/issues/135
 

No security protection against browser Extensions
-------------------------------------------------
If an copay is running when a browser extension is enabled, the browser extension
could have access to Copay internal data, and compromise the user's private key
and more. For enhanced security: disable extensions (or use incognito mode) when
using Copay.
  


Dependance on *.insight.is and peerJS servers
---------------------------------------------
Multiple insight servers have been proposed to ease the centralization dependency:
https://github.com/bitpay/copay/issues/411

Man on the middle + secret attack
---------------------------------
Copay wallet privacy could be compromised if an attack perform a Man-on-the-middle attack
on the peerJS server and also intercepts the `shared secret` string.

Does not work on Chrome iOS 
---------------------------
No webRTC support in iOS devices for now.

Wallet with a lot of Transactions
---------------------------------
Has not been tested with wallets with 100+ transactions.

Unbroadcastable tx proposals
----------------------------
   When 2 tx proposals are created at similar time, with different peers, 
    it could be that both are created to spend the same unspent outputs. 
    Therefore, once one is approved and broadcasted to the bitcoin network
    the other one wont be able to be send. Related issue:
https://github.com/bitpay/copay/issues/407

Cannot re-create same transaction twice
---------------------------------------
Due to the way transactions proposals are identified:
https://github.com/bitpay/copay/issues/382


Wallet storage is limited to 5MB 
--------------------------------
  Because is stored on browser's localStorage. Some solutions were proposed
to this limitation:
https://github.com/bitpay/copay/issues/354

