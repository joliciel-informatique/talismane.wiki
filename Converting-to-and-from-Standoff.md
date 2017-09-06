If you are annotating or correcting a corpus with tools such as [Brat](http://brat.nlplab.org/), you will need to convert your CoNLL corpus to Standoff format, correct the corpus, and then convert the Standoff file back into CoNLL format. The Talismane extensions package provides various utilities to help you in this process.

Before beginning, make sure you follow the instructions in [[Setup]].

We will base our examples on the French language pack, but it should be fairly straightforward to adapt them to other languages and corpora, by generating a language pack for your language, with, a minima, a tagset and a dependency arc set.

You can then perform the following steps:
<UL>
<LI>Analyse a corpus to produce a CoNLL file</LI>
<LI>Splitting the CoNLL file</LI>
<LI>Converting the CoNLL file to Standoff format</LI>
<LI>Converting Standoff format back to CoNLL</LI>
</UL>

<H2>Analyse a corpus to produce a CoNLL file</li>

In our case we used the Est Republicain corpus.

<pre>
java -Xmx2G -Dconfig.file=talismane-fr-X.X.X.conf -jar talismane-core-X.X.X.jar --analyse --sessionId=fr --inFile=corpus/EstRepublicain1KLines.txt --outFile=corpus/EstRepublicain1KLines.tal --logConfigFile=examples/conf/logback.xml
</pre>

<H2>Splitting the CoNLL file</H2>

It may be necessary to split the CoNLL file into bite-size chunks, otherwise Brat might be extremely slow. We have found that pages with more than 30 sentences are very slow to work with. Therefore, we first split the CoNLL file into smaller files with 30 sentences each using the following command:

<pre>
java -Xmx1G -Dconfig.file=talismane-fr-X.X.X -jar talismane-extensions-X.X.X.jar --splitConllFile --sessionId=fr  --inFile=corpus/EstRepublicain1KLines.tal --outDir=corpus/estRepublicain/ --sentencesPerFile=30
</pre>

You should now find many files in the output directory `corpus/estRepublicain/`, but with extensions _001.tal, _002.tal, etc.

<H2>Converting the CoNLL file to Standoff format</H2>

You should now be ready to convert the split CoNLL file into standoff format for Brat.
For eаch original file, Brat generally requires two files: one containing a list of sentences, separated by newlines, and including any token artefacts (e.g. ROOT tokens), and another containing the actual standoff relations.
Additionally, you need an annotations configuration file.

To generate the sentence and standoff files, you use the following command:

<pre>
java -Xmx1G -Dconfig.file=talismane-fr-X.X.X.conf -jar talismane-extensions-X.X.X.jar --toStandoff --sessionId=fr --inFile=corpus/estRepublicain/EstRepublicain1KLines_001.tal --outDir=standoff/estRepublicain/ --logConfigFile=examples/conf/logback.xml
</pre>

You should now be able to copy the two files generated into a new sub-directory under brat/data.

Also copy into this sub-directory the correct configuration file: [french/brat/annotation.conf](https://raw.githubusercontent.com/joliciel-informatique/talismane/master/talismane_core/languagePacks/french/brat/annotation.conf)

<H2>Converting Standoff format back to CoNLL</H2>

After editing the file in Brat, you probably want to convert it back to CoNLL format. This is performed using the following command:

<pre>
java -Xmx1G -Dconfig.file=conf/talismane-fr-X.X.X.conf -jar talismane-extensions-X.X.X.jar --fromStandoff --sessionId=fr --inFile=/.../brat-v1.3_Crunchy_Frog/data/estRepublicain/EstRepublicain1KLines_001.ann --outFile=fromStandoff/EstRepublicain1KLines_001.tal --logConfigFile=examples/conf/logback.xml
</pre>

Note, however, that any comments added to tags or dependency arcs in the Standoff file will be lost. In order to retain these comments in two additional columns in the CoNLL file, you can use the <i>buildInTemplate=with_comments</i> option as follows:

<pre>
java -Xmx1G -Dconfig.file=conf/talismane-fr-X.X.X.conf -jar talismane-extensions-X.X.X.jar --fromStandoff --sessionId=fr --inFile=/.../brat-v1.3_Crunchy_Frog/data/estRepublicain/EstRepublicain1KLines_001.ann --outFile=fromStandoff/EstRepublicain1KLines_001.tal --logConfigFile=examples/conf/logback.xml
 --builtInTemplate=with_comments
</pre>