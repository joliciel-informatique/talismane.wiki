Unlike raw text annotators which act on the text before sentence detection, sentence annotators act on the text after sentence detection but before tokenisation.
They are used to mark certain portions of the text as "indissociable" (tokens), and to add attributes to these tokens. They can also be used to add attributes without enforcing tokenisation decisions.

For example, the user may wish to indicate that e-mail addresses are indissociable, and to replace them by the word "EmailAddress" for analysis.
He may then wish to indicate that EmailAddress should always be tagged as a proper noun.

Sentence annotators are provided to Talismane are written in a separate file.
They are then indicated to Talismane via the <tt>talismane.core.<i>sessionId</i>.annotators.sentence-annotators</tt> configuration key, which can be overridden via the `sentenceAnnotators` command-line parameter, containing semicolon-separated paths.

## Sentence annotator file format

Lines beginning with a # will be skipped. Other lines will have the following tab-delimited format:

<pre><i>AnnotatorType</i>	<i>Regex</i>	<i>attribute1=value1</i>	<i>attribute2=value2</i>	...</pre>

The meaning of these fields is given below:

* **AnnotatorType**: the two predefined types are `RegexTokenAnnotator`, which delimits a token and separates it from its neighbors, and `RegexAttributeAnnotator`, which doesn't delimit tokens, but simply assigns attributes (see below) to any tokens identified later and contained within the regex matched by the annotator.
* **Regex**: the regular expression to be found in the text. This follows the [standard Java format](http://docs.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html).

Additional attributes can be placed in any order.
Some attributes are pre-defined and have a specific meaning in Talismane.
Unknown attributes will simply be tagged onto tokens, for use by downstream systems.

The following attributes are recognised by Talismane:
* **group**: The group to match within the regex. The default is 0, meaning the full regex.
* **caseSensitive**: `true`|`false`. Whether the regex should be handled as case-sensitive. Default is true.
* **diacriticSensitive**: `true`|`false`. Whether the regex should be handled as diacritic-sensitive. Default is true.
* **autoWordBoundaries**: `true`|`false`. Whether word boundaries should be added around the regex automatically. Default is false.
* **replacement**: The token's processed text, after corrections for encoding/spelling etc. This is the text used for finding the token in the lexicon, and determining its lemma and morpho-syntactic attributes. It is also the text used for analysis, unless analysisText has been set. Like in Java Patterns, the replacement include placeholders $1, $2, etc., which get filled in from the groups in the regex. The is only available for `RegexTokenAnnotator`.
* **analysisText**: This token's text for analysis purposes, for any machine learning features which look at the token's text directly, rather than its lexicon-derived information such as the lemma. In some cases, the analysis text might group together different tokens into a single equivalence class, for example, you may wish to analyse all numbers identically by assigning the analysis text to "999". The is only available for `RegexTokenAnnotator`.
* **posTag**: The pos-tag to assign to the token.
* **lemma**: The lemma to assign to the token.
* **lemmaType**: The only option is `originalLower`. As a lemma, assigns the originally matched text, brought to lowercase.

For example, the following annotator would replace all e-mail addresses by the word `EmailAddress` for analysis and lemma purposes, and also assign the proper noun pos-tag `NNP`:
<pre>RegexTokenAnnotator	\b([\w.%-]+@[-.\w]+\.[A-Za-z]{2,4})\b	analysisText=EmailAddress lemma=EmailAddress	posTag=NNP</pre>

Additional arguments are arbitrary and application specific attributes. For example:
<pre>RegexTokenAnnotator	\b(Joe|John|Jack|Jim) +([A-Z]\p{Alpha}+)\b	group=2	featureType=surname	language=en</pre>

In the above case, we indicate that the token defined by group 2 of the expression should be given the attributes `featureType=surname` and `language=en`. These attributes are meaningless to Talismane, but can be read from `Token.getAttributes()` for downstream applications.

## Word lists
Sentence annotator regular expressions can contain references to externally defined word lists, using the syntax <tt>\p{WordList(<i>listName</i>,<i>diacriticsOptional</i>?,<i>uppercaseOptional</i>?)}</tt>, as in:
<pre>RegexTokenAnnotator	\b(\p{WordList(FrenchNames,true)}) +([A-Z]\p{Alpha}+)\b	group=2	featureType=name	language=en</pre>

Any available word lists are contained in files, and the list of word list files is referenced in the configuration file, at the <tt>talismane.core.<i>sessionId</i>.word-lists</tt> key.

The word list file is newline-delimited.
The first line must be "Type: WordList".
The default name will be the filename.
If a line starts with the string "Name: ", the default name will be replaced by this name.
All lines starting with # are skipped. All other lines contain words.

The  command transforms this file into part of a regex.
This will be a pipe-delimited list of words.
Take a list containing "Chloé", "Marcel", "Joëlle" and "Édouard".
By default, this will be transformed into `Chloé|Marcel|Joëlle|Édouard`.
If `diacriticsOptional=true`, diacritics will not be required, and we get `Chlo[ée]|Marcel|Jo[ëe]lle|[ÉE]douard`.
If `uppercaseOptional=true`, upper-case characters are not required, and we get `[Cc]hloé|[Mm]arcel|[Jj]oëlle|[Éé]douard`.
If both are true, we get `[Cc]hlo[ée]|[Mm]arcel|[Jj]o[ëe]lle|[ÉéEe]douard`.