Now, the only thing you need to import to the cli wallet is your account name and your private key.

Start the cli wallet pointing it to a live node:

```
root@NC-PH-1346-07:~/Borderless/issue163/Borderless-core# ./programs/cli_wallet/cli_wallet --server-rpc-endpoint ws://localhost:8090
```

Set a password for your wallet, please note this password does not need to be the same as the one you have for OpenLedger, this is a new wallet and it will be secured by a new password, then we import the accounts into the new created wallet.

```
new >>> set_password mypass
set_password mypass
null
locked >>> unlock mypass
unlock mypass
null
unlocked >>> 
```

Using the private key use the following command to import account:

```
import_key "oxarbitrage.a699" privatekeygoeshere
```

And you are done, no need to claim balance, it is already there.

Use `list_my_accounts` to see your imported account.

And to check balance:

```
unlocked >>> list_account_balances oxarbitrage.a699
list_account_balances oxarbitrage.a699
31016.69330 BDS
0 CNY
0 USD

unlocked >>> 
```

You now control your web wallet created account from your cli wallet.
