### Outline  
The largest construct in the language is a Rule. Rules can be invoked by other Rules, or in some cases, directly by a player. Rules are lists of strings which are to be evaluated in order. Each string within a Rule represents another Rule, a token, a trait with a value that matches the type of the trait, a boolean, an integer, a floating point number, or if all else fails, simply a string.  
Each of these either alters the Gamestate or alters stack. The stack is cleared every time a player invokes a Rule and then it holds Objects which can be accessed by all Rules invoked thereafter.  
  
### Documentation  
Below is documentation for each of the defined tokens. Included is the depth of the stack that they will interact with (usually delete) and what they will push onto the stack.  
  
**createCard**  
depth = 3
Takes the top element of the stack as the card that is to be created, takes the second element of the stack as the slot to place the card when it is created, and takes the third element of the stack as the index of the stack in which to place the card. Setting the index to an index where a card is already present will result in moving that card and each succeeding card in the slot up one index until there are no conflicts. Setting the index to -1 will place the new card at an index 1 greater than the card in that slot with the highest index or in index 0 if no other cards are present. All elements taken in are removed from the stack and no elements are added to the stack.  
  
**removeCard**  
depth = 2  
Takes the top element of the stack as the slot from which to remove a card and takes the second element of the stack as the index of the card to be removed in that slot. The specified card is then removed. All elements taken in are removed from the stack and no elements are added to the stack.  
  
**moveCard**  
depth = 4  
...