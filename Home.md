Welcome to the evegant wiki!

# Design

General idea: production planner/tracker


## What it does
* Help to calculate acutal profits/price of manufactured item
* Help to plan logistics - how much to buy, how much of volume to transport, how often to login

## How
* Each document starts from defining main production process. Graph extension restricted to leafs only
* Production tasks can be specified by time, input resource amount, output resource amount
* Production visualization with graph, original icons
* Profit calculation based on prices from EVE-CENTRAL
* Production summary table: what to buy, how much volume, what profit will be, how long it will take
* Actual production profits: you can select completed job, and it will try to fetch prices of all inputs, price at which production was sold, and calculate actual profit.

Actions that can be planned:
* Transportation
* PI
* Invention
* Manufacturing
* Buying
* Selling