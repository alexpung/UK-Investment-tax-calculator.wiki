* Matching algorithm 
  * The matching algorithm first convert short sale of contract into acquisition of short contract. CGTA92 143(6)
    * The trades are first sorted by chronological order then the open positions are tracked as trades are processed. The program determine if a trade is "Open long", "Close long, "Open short" or "Close short". It is possible a trade to do two of these at the same time. e.g. Close a short position and open a long position. In this case the trade is split into two.
  * Short contract and long contract is treated as two distinct instrument (one with "Short" in front of the name). Matching is then done the same way as share matching.

* Settlement is not supported.
* Acquisition cost is only transaction cost. There is no money changing hand when you acquire the position.
  * Contract value is tracked for each trade and in section 104 pool. The difference in contract value is used to compute profit/loss.
  * In case of profit the profit is added to disposal proceeds. In case of loss the loss is added to allowable cost.
* FX rate of transaction cost is based on the day when it is accrued. 
* FX rate of the profit/loss is based on the day the position is closed. (Short leg contract value - long leg contract value) * FX rate of the closing leg.
* Margin payment doesn't affect the calculation besides any side tax effect when you get foreign currency. CG56060
* No effort is made on detecting if a contract is traded in "recognised futures exchange" or not. Taxpayer should pay attention to this.