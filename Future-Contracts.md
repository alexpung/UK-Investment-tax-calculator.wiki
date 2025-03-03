* Matching algorithm 
  * The matching algorithm first converts short sale of contract into acquisition of short contract. CGTA92 143(6)
    * The trades are first sorted by chronological order then the open positions are tracked as trades are processed. The program determines if a trade is "Open long", "Close long, "Open short" or "Close short". It is possible a trade to do two of these at the same time. e.g. Close a short position and open a long position. In this case the trade is split into two.
  * Short and long contracts are treated as two distinct instruments, with short contracts prefixed with 'Short'. Matching follows the same methodology as share matching.

* Settlement is not supported.
* The acquisition cost consists only of the transaction cost. No money changes hands when acquiring a position. There is no money changing hand when you acquire the position.
  * Contract value is tracked for each trade and in section 104 pool. The difference in contract value is used to compute profit/loss.
  * In case of profit the profit is added to disposal proceeds. In case of loss the loss is added to allowable cost.
* The FX rate for transaction costs is based on the day they are accrued.
* FX rate of the profit/loss is based on the day the position is closed. (Short leg contract value - long leg contract value) * FX rate of the closing leg.
* Margin payment doesn't affect the calculation besides any side tax effect when you get foreign currency. CG56060
* No effort is made to determine whether a contract is traded on a 'recognised futures exchange'. Taxpayer should pay attention to this.