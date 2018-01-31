Implementation of the AI
======================================

Used library: minimax4j
------------------------------

The Artificial Intelligence is based on the minimax algorithm that
calculates the best possible move for a given search depth. For this the library
"mimimax4j" was used. The algorithm evaluates all possible moves
up to the selected search depth and calculates the score of the board for each move with a
evaluation function implemented by us.

### Optimizations: Alpha–beta Pruning and Multithreading

The library mimimax4j not only implements the minimax algorithm,
but also additional procedures which accellerate the search extremely. 
The following optimizations are used:

1. ## Alpha–beta Pruning ##
    This optimization is the greatest part of the acceleration of the
    search method. This optimization makes branches in the search tree
    not fully investigated, which saves a lot of computational effort.

2. ## Multithreading ## 
    Through multithreading the tree is navigated with
    multiple parallel threads. This improves the search time depending on the processor used.

Search Depth
---------

The search depth can be set before each calculation of a move.
Since the number nodes grows exponential in relation to the depth, it can not any arbitrarily high - therefore, the search input depth was limited to a value between 0 and 12. The search depth was determined by empirical investigations of the operating time. For this purpose, two artificial intelligences with different evaluation functions played against each other and the time was measerung until the next move was found. At a search depth of 7, each artificial intelligence had a score in less than 10 seconds, even with many degrees of freedom of the pieces.
For this reason, a search depth of seven is intended for most moves.

Evaluation Function
------------------

The heart of the AI ​​is - in addition to the search method used - the
evaluation function. With this feature every possible move is made
examined. The higher the calculated value, the better
studied train.

### Parameters taken into account in the evaluation function

#### Number of own and beaten stones
This is the only component of the evaluation, in almost all cases
makes up the value of the board. It's the number of all your own and collected stones.
If it is determined beforehand, however, that the opponent no longer has move possibilities, then this evaluation of the pieces is irrelevant. 

#### Winning
If the opponent has no more move options, then the evaluated train is best. This is achieved by returning a really high value as evaluation. This forces the AI to take this move.
