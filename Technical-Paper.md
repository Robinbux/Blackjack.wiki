# Technical Paper

## Code Structure

The code is divided into 5 files.

- **main.c** contains the main function, in which the deck is initialized, and where player/dealer are making their moves.

- **initializeFunctions.c** contains functions, to initialize 2d arrays, for the specific card ids and the corresponding values.

- **getValueFunctions.c** contains functions, that takes the current hand of the player or dealer as an input, and returns asked integer, like the combined sum, the number of Aces etc.

- **checkFunctions.c** contains boolean functions, that checks for specific conditions.

- **utilities.c** contains additional helper functions for main.c

## Dealer behaviour

According to the official [Blackjack rules](https://www.bicyclecards.com/how-to-play/blackjack/), the dealer continues to draw new cards, until he has a total sum of 17 or more.