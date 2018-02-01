# Borderless Wallet Api Guide

## 1. Start wallet from command line

​	cli_wallet.exe --chain-id 4a93e8abe6ab5f2b935d692e13eea73cdbfb288959fb41640b829d25b7f4bd84    --server-rpc-endpoint ws://118.190.159.23:11117    --rpc-http-endpoint=127.0.0.1:8059

​	parameter：

​	 --chain-id : blockchain ID   
​        4a93e8abe6ab5f2b935d692e13eea73cdbfb288959fb41640b829d25b7f4bd84 :  Value of block chain ID  
​       --server-rpc-endpoint ：   Node server  

​      ws://118.190.159.23:11117 : Node server address

​     --rpc-http-endpoint=127.0.0.1:8059 :  http server,listen to port 8059

   



## 2.Fetching data for the whole blockchain

Command:  curl --data '{"jsonrpc": "2.0", "method": "info", "params": ["init0", 10], "id": 1}' http://127.0.0.1:8059/rpc.  

Parameter.  

--data :Send data in the way of Post.  

'{"jsonrpc": "2.0", "method": "info", "params": ["init0", 10], "id": 1}' ：   Sending contents   

http://127.0.0.1:8059/rpc : url



## 3. Set password for local wallet (applies for first-time registration)

set_password 12345678  

 parameter：  
12345678 : wallet password



## 4.Unlocking the wallet

unlock 12345678  

parameter:  
12345678 :  wallet password



## 5.Importing private key

import_key test1  5JsJAqnqTLzm5FFFGB5ux49DCAAeYrfx2rbaT8KcQA3EZKvEoLh  

parameter  
test1 : Username  
5JsJAqnqTLzm5FFFGB5ux49DCAAeYrfx2rbaT8KcQA3EZKvEoLh： Private key



## 6.  Transfer  

transfer test1 init0 100 BDS  "sfsfds"  true  0  BDS  

parameter  
test1     :   Sender(Payer)  
init0      :   Receiver(Payee)  
100      :   Transfer amount  
BDS  	：   Currency  
"sfsfds" ：   Notices/Notes  
true    :For broadcasting, field must be set as ‘true’.  
0     :  Fee  
BDS    :   Currency for fee  



### DEMO:

#### Utilising BDS to pay fees

​	 You shall fill in 0 in the fee blank, and the system will automatically compute.
​	Fee currency shall be BDS.

####  Paying fees on other assets, such as CNY   

​	Fees of other assets need to be calculated by users themselves.
 	Fee currency needs to be CNY.

​	Calculating method：

​		1.First get BDS fees

​			Use get_global_properties to get fee. The precision of BDS is 5, so 50000 is 0.50000.  

​			![](https://raw.githubusercontent.com/wiki/15963/borderless-core/1.png)

​		2. Equivalent to CNY  

​			2.1 Use get_asset CNY to get precision and equivalent ratio  
​				According to the below, precision of CNY is 5.  
​				The ratio is 1:3 (1CNY can buy 3 BDS)  
​				So the fee for CNY shall be as follows: 0.5/3= 0.16667. Actually, 0.5/3=0.16666666........, results in a recurring number due the precision being 5.     

![](https://raw.githubusercontent.com/wiki/15963/borderless-core/2.png)



## 7.Transfer2

like transfer,but returns the transaction ID along with the signed transaction.







## 8. Check account transaction history

get_account_history test1 100  

 parameter：  
test1:  Username  
100：Check recorded amount   



## 9.Check transaction details

get_account_history1  test1 100  1.11.0  

parameter：  
test1:  Username  
100：Check the recorded amount  
1.11.0 ：  Check the start point of those transactions, 1.11.0 represents the newest record.  

The command mentioned above is to check the first 100 records of test1.  
To check another previous 100 records, you can take “the smallest id of json minus 1” as the starting point   to check.    



![](https://raw.githubusercontent.com/wiki/15963/borderless-core/3.png)



## 10.How to confirm that a transaction has been completed?

 In a blockchain environment, all transactions require confirmation from nodes in order to determine that a transaction has been completed..     

1. Look up the transaction history details to get block ID. Referring to the image, the block ID is 3063398.   

   ​

   ![](https://raw.githubusercontent.com/wiki/15963/borderless-core/4.png)

2.  Query the confirmed block number and know that the confirmed block number is 3063660 through the get_dynamic_global_properties command.  

    ![](https://raw.githubusercontent.com/wiki/15963/borderless-core/5.png)


3.	A confirmation block number followed by a transaction block number indicate that the transaction has been confirmed. Confirmed transactions are non-reversible. In the above example, the transaction code is 3063398 while the confirmation code is 3063660.




