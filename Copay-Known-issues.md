Copay Known issues
==================

No security protection against browser Extensions
-------------------------------------------------
When running copay as a web page, and a browser extension is enabled, the browser extension
could have access to Copay internal data, and compromise the user's private key
and more. For enhanced security: disable extensions (or use incognito mode) when
using Copay. The best way to use Copay on browsers will be the use it
thru a Chrome or Firefox extension (both are already implemented, but not 
part of the beta launch)
  

Dependence on servers
----------------------
Insight depends Insight API servers for blockchain information and networking.


Wallet with a lot of Transactions
---------------------------------
Has not been tested with wallets with 100+ transactions.


Cannot re-create same transaction proposal after been rejected
--------------------------------------------------------------
Due to the way transactions proposals are identified:
https://github.com/bitpay/copay/issues/382


Wallet storage is limited to 5MB 
--------------------------------
  Because is stored on browser's localStorage. Some solutions were proposed
to this limitation:
https://github.com/bitpay/copay/issues/354


Rejected TX could be approved is quorum is later meet
-----------------------------------------------------
"Rejected" status is currently handled at an application level only 
https://github.com/bitpay/copay/issues/1056


Solved on 0.5.0
===========

PeerJS Denial of Service Attack
----------------------
An attacker can denial a copay wallet to access a peer js server, only by knowing 
your peerjs id and having network access to that server. Therefore, the wallet has 
no longer access to their copayers through that server (connection broker). The 
attack consist in persistently try to register into the peer server with a 
particular peer id, that connection will be refused from the server until the 
victim logs out, connection closes due inactivity (by the server) or the process
 gets restarted. The copayers can always change to other peerjs server or run their own in a private network, solutions to the problem of a centralised broker are being discussed.

Does not work on Chrome iOS 
---------------------------
No webRTC support in iOS devices for now.

Solved on 0.4.4 @ https://github.com/bitpay/copay/commit/569417e4a1422f13f20a8c15ba643c598b93b42d)
===========

Peer Trust
----------

Currently, no checks are done related the authenticity of the peer actions like
    'seen, created, or rejected' at Transaction Proposal. So, it could be possible
    that a malicious peer, participant on certain wallet, forge an action from and
    other peer.
    Related issue:
    https://github.com/bitpay/copay/issues/135

Unbroadcastable tx proposals
----------------------------
   When 2 tx proposals are created at similar time, with different peers, 
    it could be that both are created to spend the same unspent outputs. 
    Therefore, once one is approved and broadcasted to the bitcoin network
    the other one wont be able to be send. Related issue:
https://github.com/bitpay/copay/issues/407


Solved on 0.3.0
================

Man on the middle + secret attack
----------------------------------

Copay wallet privacy could be compromised if an attack perform a Man-on-the-middle attack on the peerJS server that also intercepts the shared secret string.

Address bookmarks entries could be changed and forged
-----------------------------------------------------
Address bookmarks entries could be changed and forged by the participating peers
on the wallet. Records on the address book are not signed nor verified.
Related issue: https://github.com/bitpay/copay/issues/722

Solved on 0.2.1
===============


HTTPS warnings
--------------
The Online version at  at https://bitpay.github.io/copay/app/ shows 
HTTPS warnings because *.insight.is servers do not support https yet, 
and are been used by Copay.
