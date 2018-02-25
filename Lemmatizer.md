**status: ongoing**

This annotator generates Lemmas from tokens. The current implementation optionally requires you to provide a lemma -> token dictionary. In future we hope to support true lemmatization which takes into account Parts Of Speech tag and while you can still customize the lemma dictionary.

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





- Table

# Examples

## 1. Basic Lemmatizer

