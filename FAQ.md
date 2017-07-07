**What is the state of the project?**

We will try making a new release every 6-8 weeks if possible. As always, pull requests are welcome.

**What is the difference between Zemberek2 and Zemberek-nlp**

Morphological alaysis and generation tool [Zemberek2](https://github.com/ahmetaa/zemberek) is no longer maintained. Zemberek-nlp is developed from almost scratch and shares almost no code with Zemberek2. There were several shortcomings of Zemberek2 such as: Too strict parsing, incompatible formatting, weak dictionary, complex code, slowness, no disambiguation. We aimed to fix all those issues with Zemberek-nlp and succeeded some of it. But unfortunately complexity of the code is a major issue that has hindered the development. We are working on simplifying the code and adding new functionality.

**Why is disambiguation not working well?**

Current disambiguation mechanism uses an HMM system that uses two language models. However models are trained from a relatively small and noisy corpus. Therefore disambiguation performance is sub-par. We did test a separate Perceptron system and it works much better, but we have not incorporated it to Zemberek system. Even we do that, performance will probably not be satisfactory. Hopefully we will come with a good solution in near-future releases.

**Can I use it as a stemmer-lemmatizer?**

Yes, it is trivial to access stem and lemmas from the parse result. However, for correct stemming you need good disambiguation.

**Can I add a new dictionary item programatically?**

[Yes.](https://github.com/ahmetaa/turkish-nlp-examples/blob/master/src/main/java/morphology/AddNewDictionaryItem.java) 

**Can I generate words?**

[Yes.](https://github.com/ahmetaa/turkish-nlp-examples/blob/master/src/main/java/morphology/ChangeStem.java)

**Where is word suggestion functionality?**

After version 0.11.0 there is a simple spelling functionality available in [normalization module](https://github.com/ahmetaa/zemberek-nlp/tree/master/normalization). 

**Where is deasciifier functionality?**

Currently zemberek-nlp does not offer deasciifier functionality. But there are several applications available in internet that use Deniz Yuret's deasciifier algorithm .

**Can I detect languages?**

Yes. Use [lang-id](https://github.com/ahmetaa/zemberek-nlp/tree/master/lang-id) module for this. There are also alternatives like [language-detector](https://github.com/optimaize/language-detector). Keep in mind that this module is for detecting the language of text with reasonable character count (usually more than 20 characters). It is usually not suitable for detecting the language of individual words. 

**Why is the code in English?**

Zemeberek2 code was completely Turkish. It was one of the point that made it attractive for new comers. However, we wanted Zemberek-nlp to be used in global NLP community and academia and therefore used English in the code. Not that it worked out that way, but still we stick to that decision.

**What about Libre Office or Lucene-Solr extensions?**

We do not plan to write extensions for external applications now. But it is easy to write a Turkish stemmer or lemmatizer (There is already a [Lucene-Solr Turkish Analysis](https://github.com/iorixxx/lucene-solr-analysis-turkish) project available using different NLP tools.). For LibreOffice, perhaps updating tr-spell with a really large corpus is a better idea.  

**Can I use it in Android?**

It is possible in theory, but there may be problems. Library is more suitable for server or desktop usage in it's current state. We have not made memory optimizations in the code yet (caching consumes a lot of memory and analysis return objects are unnecessarily heavy). Besides, because Java-8 is required it may not work in old versions of Android directly.

**Is Morphological analysis overrated?**

For some NLP tasks, when you have a lot of data, importance of morphological analysis accuracy diminishes. For such cases often, tools like Zemberek are only used for lemmatization and stemming. Sometimes, no morphology tools are required or unsupervised morphology tools suffice (like Speech Recognition systems). However, sparsity of Turkish is still a problem and advanced morphology is still used in some tasks such as Machine Translation, Dependency Parsing and morphological language models. That's said, some consider the recent advances in neural networks as the dawn of unsupervised methods which will reduce the value of tools like rule based morphological analysis for practical applications.

**Why don't you use an FST tool?**

Most Turkish morphological parsing tools use an FST (Finite state transducer). Oflazer, Sak and Çöltekin uses this approach. FST greatly simplifies the parser and it is very fast. However, we did not go that route because: 

- Good FST tools were not available for Java.
- Some FST tools were too low level
- You cannot modify the search graph at run-time if you use an FST tool.

We instead created a graph programatically. But our design turned out to be complex and inadequate for some exception cases.

**What are the alternatives ?**

There are many tools for Turkish NLP available. Some are:

- Kemal Oflazer's command line parser
- [Haşim Sak's](https://www.cmpe.boun.edu.tr/~hasim/) morphological parser and disambiguator.
- Çağrı Çöltekin's [Tr-morph](https://github.com/coltekin/TRmorph).
- Ali Ok's [trnltk-java](https://github.com/aliok/trnltk-java)
- ITU Turkish NLP pipeline
- Harun Reşit Zafer's [nuve](https://github.com/hrzafer/nuve)
- Deniz Yüret's deasciifier and disambiguator.
- Odtü-Sabancı Tree-bank 
- Weka, Open-NLP, NLTK, Stanford NLP and many recent Neural Network based tools can be trained for Turkish.

**I want to know about Turkish Morphology**

There are many books available for Turkish Grammar. There is also a slightly outdated documentation with perspective of Zemberek developers available [here](https://docs.google.com/document/d/1bUW6i5KrjkeID8GD7rs8tbGWapZooLmt2gmdAUvPHW8) .

**Why word "Zemberek"?**

Zemberek is the main spring of a watch. It comes from Persian word "zanbūrak زنبورك", meaning "little bee". Watch-repairing runs in our family. Long ago @mdakin picked this word as it sounds funny/interesting.