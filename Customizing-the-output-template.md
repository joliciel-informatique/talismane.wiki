It is possible to fully customize Talismane's output format using the output template functionality.

For example, if you wish to replace all missing lemmas by the original token text, you could create the file `NoMissingLemmas.ftl` using the [Freemarker template syntax](http://freemarker.org/docs/dgui.html), as follows:
<pre>
[#ftl]
[#list sentence as unit]
[#if unit.token.precedingRawOutput??]
${unit.token.precedingRawOutput}
[/#if]
[#if unit.token.index>0]
${unit.token.index?c}	${unit.token.textForCoNLL}	[#if unit.posTaggedToken.lemmaForCoNLL=="_"]${unit.token.textForCoNLL}[#else]${unit.posTaggedToken.lemmaForCoNLL}[/#if]	${unit.tag.code}	${unit.tag.code}	${(unit.posTaggedToken.morphologyForCoNLL)!"_"}	${(unit.nonProjectiveGovernor.token.index?c)!"0"}	${unit.nonProjectiveLabel!"_"}	${(unit.governor.token.index?c)!"0"}	${unit.label!"_"}
[/#if]
[#if unit.token.trailingRawOutput??]
${unit.token.trailingRawOutput}
[/#if]
[/#list]

</pre>

You would then use this file by adding the `--template=NoMissingLemmas.ftl` option to your command line.

The model available to the template when parsing is:

<table border="1">
<tr><th>class</th><th>class description</th><th>field</th><th>field description</th></tr>
<tr><td><b>sentence</b></td><td colspan="3">a top-level object, which is simply a sequence of syntaxic units, see <b>unit</b> below</td></tr>
<tr><td><b>configuration</b></td><td colspan="3">a top-level object giving more parsing details, see <a href="http://joliciel-informatique.github.io/talismane/api/com/joliciel/talismane/parser/ParseConfiguration.html">ParseConfiguration</a> for details</td></tr>
<tr><td rowspan="6"><b>unit</b></td><td rowspan="6">a single syntaxic unit, i.e. a pos-tagged token with a dependency</td><td>token</td><td>the actual <b>token</b> (see below)</td></tr>
<tr><td>posTaggedToken</td><td>the actual <b>pos-tagged token</b> (see below)</td></tr>
<tr><td>tag</td><td>it's pos-tag</td></tr>
<tr><td>governor</td><td>the token's governor (another <b>unit</b>)</td></tr>
<tr><td>label</td><td>the dependency label between the governor and the token</td></tr>
<tr><td>arc</td><td>the <a href="http://joliciel-informatique.github.io/talismane/api/com/joliciel/talismane/parser/DependencyArc.html">DependencyArc</a> represented by this unit</td></tr>
<tr><td rowspan="3"><b>posTaggedToken</br><td rowspan="3">a single <a href="http://joliciel-informatique.github.io/talismane/api/com/joliciel/talismane/posTagger/PosTaggedToken.html">PosTaggedToken</a></td><td>lemmaForCoNLL</td><td>The first lemma found for this token/pos-tag combination in the glossary</td></tr>
<tr><td>morphologyForCoNLL</td><td>The pos-tag's token morphology, combined from all entries found in the glossary</td>
<tr><td>lexicalEntries</td><td>the list of <b>lexical entries</b> found for this token/pos-tag combination (see below)</td></tr>
<tr><td rowspan="9"><b>token</b><td rowspan="9">a single <a href="http://joliciel-informatique.github.io/talismane/api/com/joliciel/talismane/tokeniser/Token.html">Token</a></td><td>text</td><td>the token that was processed by Talismane</td></tr>
<tr><td>originalText</td><td>the original token that was in the raw text</td></tr>
<tr><td>textForCoNLL</td><td>the original text with spaces replaced by underscores, and an empty entry replaced by an underscore</td></tr>
<tr><td>index</td><td>the token's placement in this sentence (starting at 1)</td></tr>
<tr><td>fileName</td><td>the file name in which the token was found</td></tr>
<tr><td>lineNumber</td><td>the line number within the file (starting at 1)</td></tr>
<tr><td>columnNumber</td><td>the column number within the line (starting at 1)</td></tr>
<tr><td>precedingRawOutput</td><td>any text in the original file that has been marked for raw output just before this token</td></tr>
<tr><td>trailingRawOutput</td><td>same as above, but to be placed just after this token</td></tr>
<tr><td rowspan="4"><b>lexical entry</b></td><td rowspan="4">a lexical entry from the lexicon, see <a href="http://joliciel-informatique.github.io/talismane/api/com/joliciel/talismane/lexicon/LexicalEntry.html">LexicalEntry</a> for details</td><td>word</td><td>the lexical form of this entry</td></tr>
<tr><td>lemma</td><td>the lemma for this entry</td></tr>
<tr><td>category</td><td>the main grammatical category for this entry</td></tr>
<tr><td>morphology</td><td>additional morpho-syntaxic details for this entry</td></tr>
</table>

When this table represents objects, their properties can be retrieved by replacing a `getXyz()` accessor method with `.xyz` in the template.