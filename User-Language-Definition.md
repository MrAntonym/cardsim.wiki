Below is the [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) grammar of the user language. For a more practical guide to its use try the [Scripting Tutorial](https://github.com/MrAntonym/cardsim/wiki/Scripting-Tutorial).  
([] enclose non-terminals, {} enclose terminals, "" enclose tokens, * follows an optional 0 or more (non-)terminals of a certain type)  
## The Grammar
program = game-name, {player-type},{trait}, {slot}, {rule}
#### Fields  
game-name = identifier  
player-type = identifier, **":"**, int  
trait = identifier, trait-type, trait-var  
trait-type = **"string"** | **"int"** | **"enum"** | **"boolean"**  
trait-var = **"["**,{identifier},**"]"** | **"int-restriction"**, **"("**,range,**")"**  
range = int, "-", int    
slot = **"universal"**, **":"**, int, [{slot-declaration}]
slot-declaration = identifier, **":"**, **"["**,{identifier},**"]"**
#### Rules
rule = **"if"**, condition, **"then"**, command, **";"** | command, **";"**  
command = [update]* ([update] | [action])  // Needs work from here on
update = [field] := ([function] | [field])  
action = {gamestate change} | ( {function} ( [param]* ) )  
{function} ( [param] ) := let {string} ( [param] ) = [program]  
param =  ( {int} | {boolean} | {string} | {float} | [field] )*  
condition = [conjunction] ( or [conjunction] )*  
conjunction = [relation] ( and [relation] )*  
relation = [expr] [rel] [expr]  
rel = < | <= | = | >= | > | !=  
expr = [term] ( [addop] [term] )*  
term = [factor] ( [mulop] [factor] )*  
factor = {int} |  ( [expr] ) | - [factor] | random [expr] //unary -, not subtraction  
field =  {player}.{slot} | universal.{slot} | {card} | {slot}.{int} | {slot}  
addop = + | - //subtraction -, not unary 
mulop = * | / | mod  

identifier consists of strings that must start with a letter - including underscore (_) and dollar sign ($) - followed by any number of letters and digits.  

[**Current Issues**]  
The curly brackets around condition in the relation definition, I don't know what they mean. They didn't seem necessary (or the condition part) so it was removed in this definition.  
How is the random supposed to be done?  