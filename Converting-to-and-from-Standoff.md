If you are annotating or correcting a corpus with tools such as [Brat](http://brat.nlplab.org/), you will need to convert your CoNLL corpus to Standoff format, correct the corpus, and then convert the Standoff file back into CoNLL format. The Talismane extensions package provides various utilities to help you in this process.

Before beginning, make sure you follow the instructions in [[Setup]].

We will base our examples on the French example corpus, but it should be fairly straightforward to adapt them to other languages and corpora, by generating a language pack for your language, with, a minima, a tagset and a dependency arc set. See https://github.com/urieli/talismane/tree/master/talismane_core/languagePacks/frenchLanguagePack for an example.

You can then perform the following steps:
<UL>
<LI>Cleaning the CoNLL file</LI>
<LI>Splitting the CoNLL file</LI>
<LI>Converting the CoNLL file to Standoff format</LI>
<LI>Converting Standoff format back to CoNLL</LI>
</UL>

<H2>Cleaning the CoNLL file</H2>

If your CoNLL corpus has governors for punctuation, these are often completely arbitrary, and yet result in a very messy sentence annotation which is difficult to read. You may wish to first remove punctution governors. This is easily accomplished with the Talismane <i>modifyCorpus</i> command.

<pre>
java -Xmx1G -jar talismane-extensions-X.X.Xb.jar languagePack=frenchLanguagePack-X.X.Xb.zip command=modifyCorpus inFile=examples/french/corpus/frWikiDisc_v1.0-full.conll outFile=data/brat/conll/frWikiDisc_v1.0-full-noPonct.conll predictTransitions=false corpusRules=examples/french/conf/removePonct.txt encoding=UTF-8
</pre>

A description of the <i>corpusRules</i> parameter is beyond the scope of the present wiki page. More details can be found in the javadoc.
See https://github.com/urieli/talismane/blob/master/talismane_extensions/src/com/joliciel/talismane/extensions/corpus/CorpusModifier.java

<H2>Splitting the CoNLL file</H2>

It may be necessary to split the CoNLL file into bite-size chunks for your interactive annotation tool. We have found that pages with more than 20 sentences are very slow to work with. Therefore, we first split the CoNLL file into smaller files with 20 sentences each using the following command:

<pre>
java -Xmx1G -jar talismane-extensions-X.X.Xb.jar languagePack=frenchLanguagePack-X.X.Xb.zip command=splitConllFile inFile=data/brat/conll/frWikiDisc_v1.0-full-noPonct.conll sentencesPerFile=20 encoding=UTF-8
</pre>

You should now find many files in the same directory as the inFile, but with extensions _001.tal, _002.tal, etc.

<H2>Converting the CoNLL file to Standoff format</H2>

You should now be ready to convert the split CoNLL file into standoff format.
Note that Standoff format generally requires two files: one containing a list of sentences, separated by newlines, and including any token artefacts (e.g. ROOT tokens), and another containing the actual standoff relations.

To generate the sentence file, you use the following command:

<pre>
java -Xmx1G -jar talismane-extensions-X.X.Xb.jar languagePack=frenchLanguagePack-X.X.Xb.zip command=toStandoffSentences inFile=data/brat/conll/frWikiDisc_v1.0-full-noPonct_001.tal outFile=data/brat/standoff/frWikiDisc_v1.0-full-noPonct_001.txt encoding=UTF-8
</pre>

To generate the actual standoff file, you use the following command:

<pre>
java -Xmx1G -jar talismane-extensions-X.X.Xb.jar languagePack=frenchLanguagePack-X.X.Xb.zip command=toStandoff inFile=data/brat/conll/frWikiDisc_v1.0-full-noPonct_001.tal outFile=data/brat/standoff/frWikiDisc_v1.0-full-noPonct_001.ann encoding=UTF-8
</pre>

You should now be able to copy the two files generated into your editing directory for your annotation tool.

<H2>Converting Standoff format back to CoNLL</H2>

After editing the file in your annotation tool, you probably want to convert it back to CoNLL format. This is performed using the following command:

<pre>
java -Xmx1G -jar talismane-extensions-X.X.Xb.jar languagePack=frenchLanguagePack-X.X.Xb.zip command=fromStandoff inFile=data/brat/standoff/frWikiDisc_v1.0-full-noPonct_001.ann outFile=data/brat/conllFixed/frWikiDisc_v1.0-full-fixed_001.tal encoding=UTF-8
</pre>

Note, however, that any comments added to tags or dependency arcs in the Standoff file will be lost. In order to retain these comments in two additional columns in the CoNLL file, you can use the <i>buildInTemplate=with_comments</i> option as follows:

<pre>
java -Xmx1G -jar talismane-extensions-X.X.Xb.jar languagePack=frenchLanguagePack-X.X.Xb.zip command=fromStandoff inFile=data/brat/standoff/frWikiDisc_v1.0-full-noPonct_001.ann outFile=data/brat/conllFixed/frWikiDisc_v1.0-full-fixed_001.tal encoding=UTF-8 builtInTemplate=with_comments
</pre>