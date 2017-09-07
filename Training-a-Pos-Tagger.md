Before beginning, make sure you follow the instructions in [[Setup]].

<h2>Training a new pos-tagger model without a lexicon</h2>

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-no-lex.conf -jar talismane-core-X.X.X.jar --train --sessionId=fr --module=posTagger --posTaggerModel=data/french/models/frPosTagger1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml
</pre>

The command line arguments replace or augment the configuration file.

The configuration file itself can be found at:

<ul>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/conf/fr-train-eval-no-lex.conf">examples/french/conf/fr-train-eval-no-lex.conf</a></li>
</ul>

The input pattern in the configuration file contains a regular expression with placeholders indicating, for each line in the training corpus, the position of the token itself %TOKEN% and the associated pos-tag %POS-TAG%. Example:

<pre>
\d+\t%TOKEN%\t.*?\t%POSTAG%(\t.*)*
</pre>

The pos-tag-set setting refers to pos-tag description file. This file contains the full list of pos-tags. Comments begin with a #.
The first two non-commented lines contain the tagset name and the locale.
Each further line has the following format:

<pre>
PosTag	description	OPEN|CLOSED|PUNCTUATION
</pre>

Example:

<pre>
Talismane 2013
fr
ADJ	adjectif	OPEN
ADV	adverbe	OPEN
CC	conjonction de coordination	CLOSED
DET	déteriminant	CLOSED
NC	nom commun	OPEN
NPP	nom propre	OPEN
P	prépostion	CLOSED
PONCT	ponctuation	PUNCTUATION
</pre>

An example of a pos-tag description file can be found at:

<ul>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/frTagset.txt">examples/french/frTagset.txt</a></li>
</ul>

For training, you can choose linear SVMs (linearSVM), maximum entropy (MaxEnt) or perceptron (Perceptron).
By default, the system uses linear SVMs.
Typically, linearSVM will give the best results, but the model will require a lot more runtime memory. Also, you need to perform a grid search on the epsilon (linearSVMEpsilon) and C (linearSVMCost) parameters to find the best model, by testing each possible combination of these on an evaluation corpus (see evaluating below).

Typical values to test are:
<ul>
<li>epsilon = 0.01, 0.1, 0.2, 0.5</li>
<li>cost = 0.125, 0.25, 0.5, 1.0, 2.0, 4.0, 8.0</li>
</ul>

Typical training setups:
<pre>
--algorithm=LinearSVM --linearSVMEpsilon=0.2 --linearSVMCost=0.5 --cutoff=1
--algorithm=MaxEnt --iterations=200 --cutoff=1
</pre>

Note that cutoff gives the number of times a features must appear to be included in the model.
For a small corpus, always use 1. For larger corpora, test with values of 1, 2, 5, 10.

The various possible training parameters can be evaluated against a default configuration of your choice, as described below under evaluation.

The configuration file also refers to sentence annotators.

The sentence annotators are used to prepare the text for proper analysis. There are several types, including:
<ul>
<li><b>RegexTokenAnnotator:</b> regex-based annotators to mark token boundaries, and possibly replace a token with another value for analysis prior to pos-tagging, e.g. replace "ven." by "vendredi"</li>
<li><b>RegexAttributeAnnotator:</b> regex-based annotators to add attributes to tokens</li>
<li><b>TextReplaceFilter:</b> filters used to transform text to lowercase, normalise quotes, etc.</li>
</ul>

The annotator files can be viewed at:
<ul>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/annotators/sentence_annotators.txt">examples/french/annotators/sentence_annotators.txt</a></li>
</ul>

<h2>Training a new pos-tagger model with a lexicon</h2>

Many of the feature types included with Talismane rely on a lexicon to extract information.

You can train the Talismane pos-tagger using one or more lexicons, in a given order.

Order is important for some features which extract information from only one lexical entry (e.g. the Lemma feature, giving the lemma from first entry of a certain lexical form), whereas for other features it is not important (e.g. the LexiconPosTag feature, giving "true" if any entry in any lexicon corresponds to the PosTag provided).

For now, lexicons must contain exactly 1 entry per line.
There can be many lexical entries for the same grapheme. They can differ on one or more lexical attributes, including the lemma, grammatical category, and morphological features such as grammatical case, gender, number etc.
Entries are read using a lexicon input regex file.
Entries are mapped to pos-tags using a pos-tag mapping file.

The lexicon input regex file gives a list of regular expressions describing how to extract each lexical attribute from the line.
The format is as follows:
<pre>
AttributeName	regular expression
</pre>

The attribute name can be any one of:
Word, Lemma, LemmaComplement, Category, SubCategory, Morphology, Gender, Number, Person, Tense, Mood, Aspect, Case, PossessorNumber  

Additional ad-hoc attributes can also be defined, and are accessible via special features for ad-hoc attributes that take the attribute name.

After the attribute name, the user can optionally indicate the capturing group that identifies the attribute value (default is 1), and whether or not the remaining regular expressions for this attribute name should be tested, which would allow multiple values for the same attribute on the same entry (default is false). For example, the following two entries tell Talismane to extract the attribute from the second group (second parentheses in the regex), and that a given entry could have both P and F listed as verb tenses.

<pre>
Tense(group=2,stop=false)	^[^\t]+\t([^\t]*\t){5}[^\t\_]*(P)
Tense(group=2,stop=false)	^[^\t]+\t([^\t]*\t){5}[^\t\_]*(F)
</pre>

Finally, it is possible to indicate a replacement attribute value different from the value indicated by the capturing group, by adding another tab-delimited column. For example, in the following case, the attribute value will be "ai" instead of "i":
<pre>
SubCategory	^[^\|]+\|Da....(i)	ai
</pre>

Complete examples of regex files can be found in:

<ul>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/lexicons/TalismaneFrClosed_regex.txt">examples/french/lexicons/TalismaneFrClosed_regex.txt</a></li>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/lexicons/glaff-1.2.1_regex.txt">examples/french/lexicons/glaff-1.2.1_regex.txt</a></li>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/lexicons/lefff-ext-3.2_regex.txt">examples/french/lexicons/lefff-ext-3.2_regex.txt</a></li>
</ul>

All of the lexicons are described in a single lexicon definition file. This file must be located in the same directory as the lexicons and their various description files.
This file contains the following information:

<ul>
<li><b>lexicons</b>: comma-delimited list of lexicon names, indicating how each lexicon will be referred to within Talismane</li>
<li><b><i>lexiconName</i>.file</b>: the file containing the actual lexicon, assumed to be contained in the same directory as the properties file.</li>
<li><b><i>lexiconName</i>.regex</b>: the file containing the various regex patterns used to extract lexical attributes from the lexicon, as described above.</li>
<li><b><i>lexiconName</i>.categories</b>: optional - if included, limits the categories that will be loaded to this list.</li>
<li><b><i>lexiconName</i>.exclusions</b>: optional - if included, reads a set of exclusions from an exclusion file,
where the first row is the list of tab-delimited attribute names to be examined, and the remaining rows are attribute values.
If for a given entry all values match, the entry is excluded.</li>
<li><b><i>lexiconName</i>.encoding</b>: the encoding used to read configuration files. If not supplied, the default encoding will be used. Note that the encoding for the actual lexicon files can be overridden in the lexicon properties file.</li>
<li><b><i>lexiconName</i>.uniqueKey</b>: optional - a comma-delimited list of lexical attributes. If included, defines lexical entry uniqueness: only one entry with a given combination of these attributes will be added, and others will be skipped</li>
</ul>

Example:

<pre>
lexicons=TalismaneFrClosed,GlaffD,LefffD
TalismaneFrClosed.file=TalismaneFrClosed.txt
TalismaneFrClosed.regex=TalismaneFrClosed_regex.txt
GlaffD.file=glaff-1.2.1_letterD.txt
GlaffD.regex=glaff-1.2.1_regex.txt
GlaffD.categories=N,V,A,R
LefffD.file=lefff-ext-3.2_letterD.txt
LefffD.regex=lefff-ext-3.2_regex.txt
LefffD.exclusions=lefff-ext-3.2_exclusions.txt
LefffD.categories=adj,adv,advneg,auxAvoir,auxEtre,nc,np,v
LefffD.encoding=Cp1252
LefffD.uniqueKey=Word,Lemma,Category,SubCategory,Morphology
</pre>

The pos-tag mapping file enables you to assign one or more pos-tag to each entry in the lexicon. It is indicated in the configuration file, to allow you to use a different pos-tag set with the same compiled lexicon.
The pos-tag mapping file has the following format:

The first line gives a tab-delimited list of lexical attribute names.
The following lines give possible values for these attributes, followed by a pos-tag (all tab-delimited).

Examples can be found in:

<ul>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/lexicons/glaff-1.2.1_posTagMap.txt">examples/french/lexicons/glaff-1.2.1_posTagMap.txt</a></li>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/lexicons/lefff-ext-3.2_posTagMap.txt">examples/french/lexicons/lefff-ext-3.2_posTagMap.txt</a></li>
</ul>

If no pos-tag mapping is provided, Talismane assumes the main grammatical category in the lexicon is already a pos-tag from your tagset.

Using lexicons in Talismane involves the following steps:

<ol>
<li>Define the lexicons in various files as per above</li>
<li>Serialize the lexicons based on a lexicon definition file, which generates a single serialized lexicon file</li>
<li>Define the pos-tag map if required in a file</li>
<li>Indicate the compiled lexicon and the pos-tag map to Talismane in its configuration file. The lexicon can also be indicated via the command-line option `lexicon`</li>
</ol>
 
The command line for serializing is:

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-serialize-lexicon.conf -jar talismane-core-X.X.X.jar --serializeLexicon --sessionId=fr --lexiconProps=examples/french/lexicons/lexicons_fr.txt --outFile=output/lexicons/lexicons_fr.zip
</pre>

You can make sure the lexicon serialized correctly using the following command (obviously replacing the wordlist by something appropriate for your lexicons):
<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-example.conf -jar talismane-core-X.X.X.jar --testLexicon --sessionId=fr --words=à,dommage,drainer,dites,que
</pre>

**Note:** that the configuration file `fr-train-eval-with-lex.conf` looks for the lexicon in the directory `output/lexicons/lexicons_fr.zip`, as indicated by the following key:

<pre>
    lexicons = [
      "output/lexicons/lexicons_fr.zip"
    ]
</pre>

If you serialized into a different directory, you need to change this configuration value. If you have a configuration file with a lexicons key, or if you want to override the location in the configration file, you can use the command-line option `--lexicon`, as follows:

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-with-lex.conf -jar talismane-core-X.X.X.jar --testLexicon --sessionId=fr --lexicon=other-location/lexicons_fr.zip  --words=à,dommage,drainer,dites,que
</pre>

The command line for training becomes:
<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-with-lex.conf -jar talismane-core-X.X.X.jar --train --sessionId=fr --module=posTagger --posTaggerModel=data/french/models/frPosTaggerLex1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml
</pre>

<h2>Evaluating a pos-tagger model with or without a lexicon</h2>

After you've trained a model, you probably want to evaluate it.
Note that when evaluating, the filters applied when training the model are automatically re-applied to the text being analysed.

The command line for evaluation is:

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-with-lex.conf -jar talismane-core-X.X.X.jar --evaluate --sessionId=fr --module=posTagger --posTaggerModel=data/french/models/frPosTaggerLex1.zip --inFile=examples/french/corpus/frWikiDisc_v1.1-test.conll --encoding=UTF8 --logConfigFile=examples/conf/logback.xml --outDir=output/evalLex suffix=_lex1
</pre>

After evaluation, the output directory specified in outDir will contain a confusion matrix file (suffix = .fscores.csv) giving the precision, recall and f-score for each pos-tag and the total accuracy, and an output file (suffix=.output.txt) giving the actual output for this evaluation corpus.

<h3>Analysing with constraints</h3>
You may wish to apply certain constraints when analysing, either forcing the pos-tagger to choose a certain pos-tag under certain circumstances, or preventing it from choosing this pos-tag.

We provide two example constraint files, centered around closed-class pos-tags (e.g. prepositions).

These can be found at:

<ul>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/features/posTaggerConstraintsClosed_fr.txt">examples/french/features/posTaggerConstraintsClosed_fr.txt</a></li>
<li><a href="https://github.com/urieli/talismane/blob/master/examples/french/features/posTaggerConstraints_fr.txt">examples/french/features/posTaggerConstraints_fr.txt</a></li>
</ul>

The first file prevents the pos-tagger from assigning a closed-class pos-tag unless the token is listed with this pos-tag in the lexicon. This is useful if you have a fairly full coverage lexicon of closed-class categories. For example, this ruleset would prevent the system from inventing new prepositions.

The second file adds, in addition to this, rules which prevent the pos-tagger from assigning open class pos-tags to items which are only listed under closed classes in the lexicon. This is useful if you have a lexicon giving, for any token in a closed class category, its possible open class categories as well. For example, this ruleset would prevent the system from claiming that "the" is an adjective.

To use constraints, add the following to your evaluation command:
<pre>
--posTaggerRules=examples/french/features/posTaggerConstraintsClosed_fr.txt
</pre>

These can also be set in the configuration file.

<h2>Analysing a raw text file</h2>
You cannot analyse raw text without first generating a sentence detector and tokeniser. These can be regex based, or you can train models to perform sentence detection and tokenisation.
For training based examples, see [[Training and evaluating all modules using the example corpus]].