To collect corpus statistics with Talismane, run the following command:

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-no-lex.conf -jar talismane-extensions-4.0.0-SNAPSHOT.jar --corpusStatistics --sessionId=fr --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --outDir=data/stats --logConfigFile=examples/conf/logback.xml
</pre>

We can also provide a previously created corpus statistics file as a reference, to detect the number of words unknown in the training corpus:

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-no-lex.conf -jar talismane-extensions-4.0.0-SNAPSHOT.jar --corpusStatistics --sessionId=fr --inFile=examples/french/corpus/frWikiDisc_v1.1-test.conll --outDir=data/stats --logConfigFile=examples/conf/logback.xml --referenceStats=data/stats/frWikiDisc_v1.1-train_stats.zip
</pre>