# # Ticket
https://github.com/shashanksingh/toy_graph_db/issues/40

# Description
* https://en.wikipedia.org/wiki/Arbitrage
* https://medium.com/@anilpai/currency-arbitrage-using-bellman-ford-algorithm-8938dcea56ea
* https://reasonabledeviations.com/2019/03/02/currency-arbitrage-graphs/
* http://courses.csail.mit.edu/6.046/spring04/handouts/ps7sol.pdf

# # Salient Points
* Known Knowns

1. Arbitrage is weighted graph problem
2. Essentially find cycles where multiplication of weights should be greater than 1 else we make loss
3. because of finite number of countries and currencies, it doesn't require  super massive  graphs

* Known Unknowns

1. apart from creating hypothetically, how to get actual data to find arbitrage and see if it works
2. Why do you need toy graph db to solve this problem ?

* Unkown Unkowns 

we don't know, what we don't know.
(update later with what was discovered)


* How to generate input data

`pip install forex-python`

`from forex_python.converter import CurrencyRates`

`c = CurrencyRates()`

`currencies = c.get_rates('USD').keys()`

`for currency in currencies:`

   `c.get_rates(currency)`

