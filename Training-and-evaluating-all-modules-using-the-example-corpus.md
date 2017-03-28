For now, this page simply lists the commands for training and evaluating all modules using the example corpus.

## Train a sentence detector

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --train --module=sentenceDetector --inFile="examples/french/corpus/frWikiDisc_v1.1-sentence-train.txt" --logConfigFile=data/conf/logback.xml --sentenceModel="data/french/models/sentenceTest1.zip"
</pre>

**Note:** In this case, there was a sentence file available with one sentence per line. If this file isn't available, sentences can be reconstructed from a CoNLL file or equivalent.
To do this, we add the following settings to the configuration file:

<pre>
    sentence-detector {
      train {
        corpus-reader = com.joliciel.talismane.tokeniser.TokenRegexBasedCorpusReader
        input-pattern = ${input-pattern}
        ...
      }
    }
</pre>

## Evaluate the sentence detector

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --evaluate --module=sentenceDetector --sentenceModel="data/french/models/sentenceTest1.zip" --inFile=examples/french/corpus/frWikiDisc_v1.1-sentence-test.txt --encoding=UTF8 --logConfigFile=examples/conf/logback.xml --outDir=data/french/eval/sentence
</pre>

## Train a tokeniser

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --train --module=tokeniser --inFile="examples/french/corpus/frWikiDisc_v1.1-train.conll" --logConfigFile=data/conf/logback.xml --tokeniserModel="data/french/models/tokeniserTest1.zip"
</pre>

## Evaluate the tokeniser
<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --evaluate --module=tokeniser --tokeniserModel="data/french/models/tokeniserTest1.zip" --inFile=examples/french/corpus/frWikiDisc_v1.1-test.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml --outDir=data/french/eval/tokeniser
</pre>

## Train pos-tagger without a lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --train --module=posTagger --posTaggerModel=data/french/models/frPosTagger1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml
</pre>

## Serialize a lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --serializeLexicon --lexiconProps=examples/french/lexicons/lexicons_fr.txt --outFile=data/french/lexicons/lexicons_fr.zip
</pre>

##  Test the lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --testLexicon --lexicon=data/french/lexicons/lexicons_fr.zip  --words=à,dommage,drainer,dites,que
</pre>

## Train a pos-tagger with the lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --train --module=posTagger --posTaggerModel=data/french/models/frPosTaggerLex1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml --lexicon=data/french/lexicons/lexicons_fr.zip
</pre>

It is also possible to add the serialized lexicon to the configuration file, in the setting `lexicons`. It is then no longer necessary to add it to the command line. This is done by adding the following settings to the configuration file:

<pre>
    lexicons = [
      "data/french/lexicons/lexicons_fr.zip"
    ]
</pre>

## Evaluate the pos-tagger with the lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --evaluate --module=posTagger --posTaggerModel=data/french/models/frPosTaggerLex1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-test.conll --encoding=UTF8 --lexicon=data/french/lexicons/lexicons_fr.zip --logConfigFile=examples/conf/logback.xml --outDir=data/french/eval/posTagger suffix=_lex1
</pre>

## Train a parser with the lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --train --module=parser --parserModel=data/french/models/frParserLex1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml --lexicon=data/french/lexicons/lexicons_fr.zip
</pre>

## Evaluate the parser with the lexicon

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --evaluate --module=parser --parserModel=data/french/models/frParserLex1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-test.conll --encoding=UTF8 --lexicon=data/french/lexicons/lexicons_fr.zip --logConfigFile=examples/conf/logback.xml --outDir=data/french/eval/parser suffix=_lex1
</pre>