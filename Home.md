### Position
	Take profit / Stop Loss - Done
	Close - Done
	PositionModify - Done
### Order	
	Take profit / Stop Loss - Done
	Order needs to be updated once we Trigger to open a Position - Done
	Trigger Position - Done
	Cancel - Done
	Expiration - Done

### Balances
     Pending Order - Ok
     Cancel Pending orders - Ok
     Trigger Pending orders - OK
     Trigger Position close - OK

Exceptions:
 System is in halt and later starting with the current price way off, this ll liquidate positions and open pending orders causing a cascate of events.

### Web

 ```
 Load Algorithms Execution Graph table from the API
 Live view updates in real time like on the Simulation
 Adjust Indicators to get the correct template with number of inputs and type based on the indicator name
 Auth
 Theme update
 pkg update
 dark mode
 Web Buy/Sell/Close/Invert
 ```

 ```
 Adjust Live/Simulation modes (need to think more)
 Think how to display the current profit/Loss live
 Let the user Cancel/Close/Amend Positions and Orders
 ```