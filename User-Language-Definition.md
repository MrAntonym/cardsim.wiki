Below is a formal definition of the user language followed by an explanation for practical use.
([] enclose non-terminals, <> enclose terminals, "" enclose tokens, * follows an optional 0 or more (non-)terminals of a certain type)\s\s
\s\s
[program] -> [rule] [rule]*\s\s
[rule] -> [condition] --> [command] ";"\s\s
[command] -> [update]* ([update] | [action])\s\s
[update] -> [field] := ([function] | [field])\s\s
[action] -> <gamestate change> | ([function] "(" [param]* ")")\s\s
[function] "(" [param] ")" := "let" <string> "(" [param] ")" "=" [program]\s\s
[param] ->  (<int> | <boolean> | <string> | <float> | <player> | <card> | <slot> | (<slot> "." <int>))*\s\s
\s\s
condition -> conjunction ( or conjunction )*\s\s
conjunction -> relation ( and relation )*\s\s
relation -> expr rel expr | { condition }\s\s
rel -> < | <= | = | >= | > | !=\s\s
expr -> term ( addop term )*\s\s
term -> factor ( mulop factor )*\s\s
factor -> <int> |  ( expr ) | - factor | random [ expr ]\s\s
field ->  <player>.<card | slot> | <card>.<|> | <slot>.<card | >                //need to finish\s\s
addop -> + | -\s\s
mulop -> * | / | mod\s\s
\s\s
[**Current Issues**]\s\s
The curly brackets around condition in the relation definition, I don't know what they mean.\s\s
Definitions whose syntax was ambiguous or that I didn't understand are preceded by a ?.\s\s
Cleanup of syntax is only done up to [param].\s\s