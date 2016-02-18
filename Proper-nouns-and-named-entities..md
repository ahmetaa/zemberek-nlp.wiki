In the NLP terminology most applications uses the a concept of "Named Entities" (NE) instead of "Proper Nouns". Often, NEs consist of more than one word. Such as:

"Türkiye", "Cahit Arf", "Kemal Tahir" or "Muğlak İşler Müdürlüğü". NE's may contain regular words in it. The task of identifying NE's in a document or sentence is calle "Named Entity Recognition" or NER. It is a higher level task than morphological analysis.

Zemberek in it's current form does not find NEs. It only can tell if a word is a Proper Noun or not. However, there are problems with this. 

Because Zemberek is a dictionary based system, proper nouns should be in the dictionary. And there are some of them available. However, there are cases that it is hard to decide if a word is a proper noun or not. For example: