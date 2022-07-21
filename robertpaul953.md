# Advanced Manual Smart Contract Audit

<div style="text-align:center"><img src="./logo.png" /></div>

### Project: Fuel
### Website: http://fueltoken.net/
### Contract Address: 0x689500593721f3202Ee994d11007741959fad183
> **_Disclaimer:_**  Coinsult is not responsible for any financial losses. Nothing in this contract audit is
financial advice, please do your own research..


## Disclaimer
Coinsult is not responsible if a project turns out to be a scam, rug-pull or honeypot. We only provide a
detailed analysis for your own research.
Coinsult is not responsible for any financial losses. Nothing in this contract audit is financial advice,
please do your own research.
The information provided in this audit is for informational purposes only and should not be considered
investment advice. Coinsult does not endorse, recommend, support or suggest to invest in any project.
Coinsult can not be held responsible for when a project turns out to be a rug-pull, honeypot or scam.

## Tokenomics
|Rank |Address |Quantity (Token) |Percentage|
|-|-|-|-|
|1| 0x50833d3390d947b86a0a59a1bf222b5129ee3311 | 100,000,000 |100.0000%|

## Source Code
Coinsult was comissioned by Fuel to perform an audit based on the following smart
contract: https://bscscan.com/address/0x689500593721f3202Ee994d11007741959fad183#code

## Manual Code Review
In this audit report we will highlight all these issues:
### :green_circle: Low-Risk
6 low-risk code <br>
issues found
### :yellow_circle: Medium-Risk
0 medium-risk code <br>
issues found
### :red_circle: High-Risk
0 high-risk code <br>
issues found<br>

:green_circle: **Low-Risk**: Could be fixed, will not bring problems.

### Contract contains Reentrancy vulnerabilities
Additional information: This combination increases risk of malicious intent. While it may be justified
by some complex mechanics (e.g. rebase, reflections, buyback).
More information: [Slither](https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities)

```s
function _transfer(
 address from,
 address to,
 uint256 amount
) private {
 require(from != address(0), "ERC20: transfer from the zero address");
 require(to != address(0), "ERC20: transfer to the zero address");
 require(amount &gt; 0, "Transfer amount must be greater than zero");
 if(from != owner() &amp;&amp; to != owner())
 require(amount = _maxTxAmount)
 {
 contractTokenBalance = _maxTxAmount;
 }
 bool overMinTokenBalance = contractTokenBalance &gt;= numTokensSellToAddToLiquidity;
 if (
 overMinTokenBalance &amp;&amp;
 !inSwapAndLiquify &amp;&amp;
 from != uniswapV2Pair &amp;&amp;
 swapAndLiquifyEnabled
 ) {
contractTokenBalance = numTokensSellToAddToLiquidity
 }
 }
```

### Recommendation
Apply the check-effects-interactions pattern.

### Exploit scenario
```s
function withdrawBalance(){
 // send userBalance[msg.sender] Ether to msg.sender
 // if mgs.sender is a contract, it will call its fallback function
 if( ! (msg.sender.call.value(userBalance[msg.sender])() ) ){
 throw;
 }
 userBalance[msg.sender] = 0;
}
```
Bob uses the re-entrancy bug to call withdrawBalance two times, and withdraw more than its initial
deposit to the contract