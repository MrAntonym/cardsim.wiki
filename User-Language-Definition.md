Below is a formal definition of the user language. For a more practical guide to its use try the [Scripting Tutorial](https://github.com/MrAntonym/cardsim/wiki/Scripting-Tutorial).  
([] enclose non-terminals, {} enclose terminals, "" enclose tokens, * follows an optional 0 or more (non-)terminals of a certain type)  
  
[program] -> [rule] [rule]*  
[rule] -> "if" [condition] "then" [command] ";" | [command]  
[command] -> [update]* ([update] | [action])  
[update] -> [field] := ([function] | [field])  
[action] -> {gamestate change} | ( {function} "(" [param]* ")" )  
{function} "(" [param] ")" := "let" {string} "(" [param] ")" "=" [program]  
[param] ->  ( {int} | {boolean} | {string} | {float} | [field] )*  
[condition] -> [conjunction] ( "or" [conjunction] )*  
[conjunction] -> [relation] ( "and" [relation] )*  
[relation] -> [expr] [rel] [expr]  
[rel] -> "<" | "<=" | "=" | ">=" | ">" | "!="  
[expr] -> [term] ( [addop] [term] )*  
[term] -> [factor] ( [mulop] [factor] )*  
[factor] -> {int} |  "(" [expr] ")" | "-" [factor] | "random" [expr] //unary -, not subtraction  
[field] ->  {player} "." {slot} | "universal" "." {slot} | {card} | {slot} "." {int} | {slot}  
[addop] -> "+" | "-" //subtraction -, not unary 
[mulop] -> "*" | "/" | "mod"  
  
[**Current Issues**]  
The curly brackets around condition in the relation definition, I don't know what they mean. They didn't seem necessary (or the condition part) so it was removed in this definition.  
How is the random supposed to be done?  