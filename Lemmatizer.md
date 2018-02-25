**status: ongoing**

This annotator generates Lemmas from tokens. The current implementation requires you to provide a lemma -> token dictionary. In future we hope to support true lemmatization which takes into account Parts Of Speech tag of the word and we will also hold a default dictionary which you can customize.

sample of lemma -> token dictionary.  
`lemma 'LemmakeySep (->)' Token1 'LemmaValSep (\t)' Token2` 
```
understand	->	understands	understand	understood	understanding
under-stand	->	under-standing	under-stand
understate	->	understated	understate	understates	understating
understatement	->	understatement	understatements
understeer	->	understeer	understeers
understudy	->	understudies	understudy	understudying
```
save and reference lemma dictionary when creating the Lemmatizer.





-- Table

#Examples

##1. Basic Lemmatizer