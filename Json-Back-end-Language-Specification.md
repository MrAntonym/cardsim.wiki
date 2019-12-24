### Outline  
The largest construct in the language is a Rule. Rules can be invoked by other Rules, or in some cases, directly by a player. Rules are lists of strings which are to be evaluated in order. Each string within a Rule represents another Rule, a token, a trait with a value that matches the type of the trait, a boolean, an integer, a floating point number, or if all else fails, simply a string.  
Each of these either alters the Gamestate or alters stack. The stack is cleared every time a player invokes a Rule and then it holds Objects which can be accessed by all Rules invoked thereafter.  
  
### Documentation  
Below is documentation for each of the defined tokens. Included is the depth of the stack that they will interact with (usually delete), what they will push onto the stack, and what each input is to be (1 is the top of the stack, etc.).  
  
**createCard**  
depth = 3  
1: (card) the type of card that is to be created.  
2: (slot) the slot where the card is to be placed after it is created.  
3: (int) the index of the slot where the card is to be inserted.  
Setting the index to an index where a card is already present will result in moving that card and each succeeding card in the slot up one index until there are no conflicts. Setting the index to -1 will place the new card at an index 1 greater than the card in that slot with the highest index or in index 0 if no other cards are present. All elements taken in are removed from the stack and no elements are added to the stack.  
  
**removeCard**  
depth = 2  
1: (slot) the slot where the card to be removed is located.  
2: (int) the index of the slot where the card is located.
The specified card is removed from the gamestate. All elements taken in are removed from the stack and no elements are added to the stack.  
  
**moveCard**  
depth = 4  
1: (slot) the slot where the card begins.  
2: (int) the index of the slot where the card begins.  
3: (slot) the slot where the card is to be inserted.  
4: (int) the index of the slot where the card is to be inserted.  
Setting the index to an index where a card is already present will result in moving that card and each succeeding card in the slot up one index until there are no conflicts. Setting the target index to -1 will move the card to an index 1 greater than the card in that slot with the highest index or in index 0 if no other cards are present. All elements taken in are removed from the stack and no elements are added to the stack.  

**setCardState**  
depth = 3  
1: (slot) the slot where the card is located.  
2: (int) the index of the slot where the card is located.  
3: (state) the state to which the card should be changed.  
All stack elements that are taken in are removed from the stack and no elements are added to the stack.  

**addCardTrait**  
depth = 3
1: (slot) the slot where the card is located.  
2: (int) the index of the slot where the card is located.  
3: (trait) the trait which is to be added to the card.  
All stack elements that are taken in are removed from the stack and no elements are added to the stack.  

**removeCardTrait**  