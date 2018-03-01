**status: ongoing**

This annotator generates Lemmas from tokens. The current implementation optionally requires you to provide a lemma -> token dictionary. In future we hope to support true lemmatization which takes into account Parts Of Speech tag in addition to you being able to load your own the lemma dictionary.[Here](https://raw.githubusercontent.com/JohnSnowLabs/spark-nlp/master/src/main/resources/lemma-corpus/AntBNC_lemmas_ver_001.txt) is the default lemma dictionary


sample of lemma -> token dictionary.  
`lemma 'KeyDelimiter (->)' Token1 'ValueDelimiter (\t)' Token2` 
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

