Welcome to the evegant wiki!

## What it does
* Calculate acutal/teretical profits/price of manufactured item

## What it does not
* Does not help to find out what is profitable to manufacture
* Does not help to find stations/moons good for manufacturing
* Does not manage trade

## [[Line view]]

Abstract production view - how much item will cost, what is needed.

* Line graph: nodes are jobs and connections are transportation/use
* Line stats table: rows are inputs, outputs, groups and totals. Colums are prices, volumes, ammouts

## Active jobs view

Job - real production - overview, i.e implementation of line, with real data from game.

* Current jobs table
* Job report table

## Stokpile stauts
* Per factory stockpile status, with dayly/weekly/monthly active jobs input requirements

## Dependencies

* Python 3
* [[Eve Toolkit]]
* PyQT 5
* PyYaml
* numpy (only 32 bit version available as installer for windows)

## How
* Production tasks are specified by runs
* Production visualization with graph, original icons
* Profit calculation based on prices from [[EVE-CENTRAL]]
* Production summary table: what to buy, how much volume, what profit will be, how long it will take
* Actual production profits: you can select completed job, and it will try to fetch prices of all inputs, price at which production was sold, and calculate actual profit.
* Automatic [[calculation of production runs]] needed for main production using numpy
