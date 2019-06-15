Below is a formal definition of the user language followed by an explanation for practical use.  
([] enclose non-terminals, <> enclose terminals, "" enclose tokens, * follows an optional 0 or more (non-)terminals of a certain type)  
  
[program] -> [rule] [rule]*  
[rule] -> [condition] --> [command] ";"  
[command] -> [update]* ([update] | [action])  
[update] -> [field] := ([function] | [field])  
[action] -> <gamestate change> | ( [function] "(" [param]* ")" )  
[function] "(" [param] ")" := "let" <string> "(" [param] ")" "=" [program]  
[param] ->  (<int> | <boolean> | <string> | <float> | <player> | <card> | <slot> | (<slot> "." <int>))*  
  
[condition] -> [conjunction] ( "or" [conjunction] )*  
[conjunction] -> [relation] ( "and" [relation] )*  
?[relation] -> [expr] [rel] [expr] | { condition }  
[rel] -> "<" | "<=" | "=" | ">=" | ">" | "!="  
[expr] -> [term] ( [addop] [term] )*  
[term] -> [factor] ( [mulop] [factor] )*  
?[factor] -> <int> |  "(" [expr] ")" | "-" [factor] | random [ expr ] //unary -, not subtraction  
[field] ->  <player>.<slot> | "universal".<slot> | <card> | <slot>.<int> | <slot>  
[addop] -> "+" | "-" //subtraction -, not unary 
[mulop] -> "*" | "/" | "mod"  
  
[**Current Issues**]  
The curly brackets around condition in the relation definition, I don't know what they mean.  
Definitions whose syntax was ambiguous or that I didn't understand are preceded by a ?.  
Cleanup of syntax is only done up to [param].  
How is the random supposed to be done?  