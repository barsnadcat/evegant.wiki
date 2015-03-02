Welcome to the evegant wiki!

## What it does
* Help to calculate acutal/teretical profits/price of manufactured item
* Help to plan logistics - how much to buy, how much of volume to transport, how often to login

## What it does not
* Does not help to find out what is profitable to manufacture
* Does not help to find stations/moons good for manufacturing
* Does not help to manage trade

## [[Production line view]]
* Production line graph: nodes are jobs and connections are transportation/use
* Production line stats table: rows are inputs, outputs, groups and totals. Colums are prices, volumes, ammouts

## Active jobs view
* Current jobs table
* Job report table

## Stokpile stauts
* Per factory stockpile status, with dayly/weekly/monthly active jobs imput requirements

## Dependencies

* PyQT 5
* Python 3
* [[Eve Toolkit]]

## How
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