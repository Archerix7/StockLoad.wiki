# Welcome to the StockLoad wiki!

## Summary
This short library provides a few functions to calculate the elements in a pile inspired by a method called stars and bars.
### Keywords: Combinatorics, Combinations, Stars and Bars, Pile, Stock 
 
## Some background

Stars and bars is a nice trick to calculate the number of possibilities to stack n piles consisting of m elements in sum. 


![Pile](https://user-images.githubusercontent.com/17660793/101965850-5486ce80-3c16-11eb-9fc9-cecf9e0ce144.png)

It turns out the binomial coefficient is a pretty good method solve that problem. The binomial coefficient return the number of possibilities one can choose k differentiable elements from a set of n elements without repitition. The figure below shows how the piling problem can be transferred into a combination problem. It is well known as Stars and Bars. As the there are three piles, there are three subsets. Two makers (bars) are sufficient two generate them. The sperated elements (stars) show the number of element per pile. Empty piles are allowed. 


![intoSaB](https://user-images.githubusercontent.com/17660793/101966640-ce1fbc00-3c18-11eb-84b7-abf20b467b6f.png)

As we move the bars, we generate new combinations (AS depicted below).

![Combinations](https://user-images.githubusercontent.com/17660793/101967851-aaf70b80-3c1c-11eb-88a1-14ba9513b85b.png)


Knowing the positions of the bars only as well as the total number of elements we can calculate how many items a pile has.
## The Library

The library takes in any lexical combination of letters from A to Z e.g. "ABC", "ADLO", "AGN" as well as the last letter possible and returns an array showing the number of elements per pile.



 
 



  

