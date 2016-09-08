<style>
   .info {
	  border-style: outset;
	  border-width: 3px;
	  border-color: #993300;
	  background-color: #FFFF99;
	}
	
	.alert {
	  border-style: outset;
	  border-width: 3px;
	  border-color: #993300;
	  background-color: #FF9966;
	  }
</style>

<p>Unlike text filters, token filters are used to mark certain portions of the text as "indissociable", and optionally to replace them with a replacement text when performing analysis. These portions will never be broken up into several different tokens. The tokeniser may still join them with other atomic tokens to create larger tokens containing them.</p>
<p>For example, the user may wish to indicate that e-mail addresses are indissociable, and to replace them by the word "EmailAddress" for analysis. He may then wish to indicate that EmailAddress should always be treated as a proper noun, using a pos-tagger rule.</p>
<p>Token filters are provided to Talismane in a configuration file using the <tt>tokenFilters</tt> command-line parameter. The indicated token filters will either precede the default filters for a given language, or replace them. In the latter case, the file path should be preceded with the string "replace:". Lines beginning with a # will be skipped. Other lines will have the following format:</p>
<pre><i>FilterType</i>	<i>Regex</i>	<i>Replacement*</i></pre>
<p>The meaning of these fields is given below:</p>
<li><b>FilterType:</b> the two predefined types are TokenRegexFilter, which delimits a token and separates it from its neighbors, and AttributeRegexFilter, which doesn't delimit tokens, but simply assigns attributes (see below) to any tokens matched by the filter. Optionally, the filter type can be followed by a comma-delimited series of arguments inside parentheses.</li>
<li><b>Regex:</b> the regular expression to be found in the text. This follows the <a href="http://docs.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html">standard Java format</a>.</li>
<li><b>Replacement:</b> The replacement for this token, when analaysing. Like in Java Patterns, can include placeholders $1, $2, etc., which get filled in from the groups in the regex.</li>

<p>For example, the following filter would replace all e-mail addresses by the word EmailAddress:</p>
<pre>TokenRegexFilter	\b([\w.%-]+@[-.\w]+\.[A-Za-z]{2,4})\b	EmailAddress</pre>

<p>As mentioned above, token filters can include a list of arguments. These are comma-delimited inside parentheses.
The following arguments are predefined:</p>
<li><b>possibleSentenceBoundary</b>: true|false. Default is <tt>true</tt>. If <tt>false</tt>, the token cannot contain a sentence boundary. Useful for marking certain periods as non-boundaries.</li>
<li><b>group</b>: the group number within the regular expression, that indicates the actual text to be marked for tokenising.
This is useful when some context is required to determine which text needs to be marked, but the context itself should not be marked.
More information about groups can be found <a href="http://docs.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html">in the Groups and Capturing section of the Java Pattern class</a>. By default, the entire regex is marked.</li>

<p>Additional arguments are arbitrary and application specific attributes. For example:</p>
<pre>TokenRegexFilter(group=2,featureType=name,language=en)	\b(\p{WordList(FrenchNames,true)}) +([A-Z]\p{Alpha}+)\b</pre>
<p>In the above case, we indicate that the token defined by group 2 of the expression should be given the attributes <tt>featureType=name</tt> and <tt>language=en</tt>. These attributes are meaningless to Talismane: but they can be read from Token.getAttributes() for downstream applications.</p>

<p>Note in the above example the <tt>\p{WordList(FrenchNames,true)}</tt> in the regular expression. Token filters can include a word list in a regular expression, which is read from a newline-delimited file. The word list must be included in the external resources directory. Regarding this file, the first line must be "Type: WordList", otherwise an exception gets thrown. The default name will be the filename. If a line starts with the string "Name: ", the default name will be replaced by this name. All lines starting with # are skipped. All other lines contain words.</p>

<p>The <tt>\p{WordList(<i>name</i>,<i>diacriticsOptional</i>*,<i>uppercaseOptional</i>*)}</tt> command transforms this file into part of a regex. This will be a pipe-delimited list of words. Take a list containing "Chloé", "Marcel", "Joëlle" and "Édouard". By default, this will be transformed into <tt>Chloé|Marcel|Joëlle|Édouard</tt>. If <tt>diacriticsOptional=true</tt>, diacritics will not be required, and we get <tt>Chlo[ée]|Marcel|Jo[ëe]lle|[ÉE]douard</tt>. If <tt>uppercaseOptional=true</tt>, upper-case characters are not required, and we get <tt>[Cc]hloé|[Mm]arcel|[Jj]oëlle|[Éé]douard</tt>. If both are true, we get <tt>[Cc]hlo[ée]|[Mm]arcel|[Jj]o[ëe]lle|[ÉéEe]douard</tt>.</p>