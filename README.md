(base) PS C:\Users\User\Documents\ESILV\Année 4\Semestre 2\COMMO\Projet_COMMO_Iron_Ore> # Iron Ore Statistical Arbitrage
>> 
>> Final project for the ESILV course Commodity Markets and Models.
>> 
>> This project implements a market-neutral statistical arbitrage strategy
>> on iron ore related equities using cointegration and optimization.
>> 
>> ## Strategy
>> 
>> 1. Build a universe of iron ore related equities
>> 2. Select a cointegrated basket
>> 3. Optimize weights with Gurobi under market-neutral constraint
>> 4. Trade the spread using a rolling Z-score
>> 
>> ## Data
>>
>> Daily OHLCV data downloaded from Yahoo Finance (2015–2025).
>>
>> ## Files
>>
>> trading_game1_iron_ore.ipynb : full implementation
>> iron_ore_dataset.csv : dataset used in the strategy

