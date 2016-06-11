Welcome to the PayCheck wiki!

Testing with [Ethereum Wallet win64 0.7.4](https://github.com/ethereum/mist/releases) produces the following:

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemB%20contract%20deployed%201.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemB%20contract%20deployed%202.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemB%20contract%20deployed%203.png)

As expected, attempting to send Eth directly to RedeemC was rejected:

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%201.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%204.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%205.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%206.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%207.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%208.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%209.png)

![](https://github.com/JasonCoombs/PayCheck/blob/master/RedeemC%20contract%20test%2010.png)

After setting the staff address for the RedeemB contract, attempted to call RedeemA from the staff wallet (rejected, as expected, because RedeemB's RedeemA function can only be called by owner not by staff):

![](https://github.com/JasonCoombs/PayCheck/blob/master/redeemB%20test%20func%20redeemA.png)