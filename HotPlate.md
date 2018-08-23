# Background
In this assignment you will compute the steady state temperature distribution over a piece of metal. This steady state analysis solves a system of partial differential equations numerically and is used in solving many physics problems. Similar matrix algorithms are also used in analyzing airplane wing and automobile pressure distributions through fluid flow dynamics simulations.

# Requirements
Given a 2D array of numbers (not necessarily integers) representing the temperature at a specific point of a hot piece of metal, calculate the temperature of the hot plate until no value changes more than 0.1 degrees. The way you will calculate how a cell should change is by taking the average of its 4 direct neighbors (North, East, South, West) rounded to two decimal values. Assume the values beyond the edges are 0. Your program should return a 2D array of numbers.

# Example

Given:

--| col1  | col2  | col3 |
--| --- | ---- | ---- |
row1 | 0.0 | 100.0 | 30.7 |
row2 | 10.5 | 45.0 | 50.3 |
row3 | 11.1 | 33.5 | 48.2 |

After 1 iteration:

--| col1  | col2  | col3 |
--| --- | ---- | ---- |
row1 | 27.625 | 18.925 | 37.575 |
row2 | 14.025 | 48.575 | 30.975 |
row3 | 11 | 26.075 | 20.95 |