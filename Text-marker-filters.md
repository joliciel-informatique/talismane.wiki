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

<p>Many input texts have sections that need to be parsed and other sections that should be skipped or replaced. For example, in XML, it may only be necessary to parse text contained between certain tags, and to skip certain tags inside that text.</p>
<p>The simplest way to do this is by applying regular expression filters to the raw text, using the <tt>textFilters</tt> argument. The indicated text marker filters will either precede the default filters for a given language, or replace them. In the latter case, the file path should be preceded with the string "replace:".</p>
<p>The <tt>textFilters</tt> file has the following tab-delimited format per line:</p>
<pre><i>FilterType</i>	<i>Markers</i>	<i>Regex</i>	<i>GroupNumber*</i>	<i>Replacement</i></pre>
<p>The meaning of these fields is given below:</p>
<li><b>FilterType:</b> currently the only allowable value is RegexMarkerFilter</li>
<li><b>Markers:</b> a comma-delimited list of markers to be applied by this filter. See marker types below.</li>
<li><b>Regex:</b> the regular expression to be found in the text. This follows the <a href="http://docs.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html">standard Java format</a>.</li>
<li><b>GroupNumber*:</b> the group number within the regular expression, that indicates the actual text to be marked.
This is useful when some context is required to determine which text needs to be marked, but the context itself should not be marked.
More information about groups can be found <a href="http://docs.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html">in the Groups and Capturing section of the Java Pattern class</a></li>
<li><b>Replacement:</b> Only required if the FilterType is REPLACE. Like in Java Patterns, can include placeholders $1, $2, etc., which get filled in from the groups in the regex.</li>
<br/>
<div class="info"><b>Default group </b> By default, if a regex contains groups (marked by parentheses), and the <tt>GroupNumber</tt> parameter is omitted, Talismane will assume that the entire expression will be marked. To select a specific group for marking, explicitly enter the group number. Groups are numbered starting at 1 in the order in which their opening parenthesis appears, with group 0 always referring to the entire expression.</div>

<p>Below is a table of allowable markers. Markers are either stack based or unary. Stack-based markers mark both the beginning and end of section of text, and can be nested. Unary markers apply a single action at a given point in the text: if unary markers (e.g. start and end markers) are placed inside an area marked by a stack-based marker, their action will only affect this area. For maximum robustness, the best strategy is to reserve stack-based markers for very short segments, and use unary markers instead of excessive nesting.<br/></p>
<table border="1">
<tr><th>Marker type</th><th>Description</th></tr>
<tr><td>SKIP</td><td>Skip any text matching this filter (stack-based).</td></tr>
<tr><td>INCLUDE</td><td>Include any text matching this filter (stack-based).</td></tr>
<tr><td>OUTPUT</td><td>Skip any text matching this filter, and output its raw content in any output file produced by Talismane (stack-based).</td></tr>
<tr><td>SENTENCE_BREAK</td><td>Insert a sentence break.</td></tr>
<tr><td>SPACE</td><td>Replace the text with a space (unless the previous segment ends with a space already). Only applies if the current text is marked for processing.</td></tr>
<tr><td>REPLACE</td><td>Replace the text with another text. Should only be used for encoding replacements which don't change meaning - e.g. replace "&amp;eacute;" by "é". Only applies if the current text is marked for processing.</td></tr>
<tr><td>STOP</td><td>Mark the beginning of a section to be skipped (without an explicit end).<br/>
Note that the processing will stop at the beginning of the match.<br/>
If this marker is placed inside an area marked by SKIP, INCLUDE or OUTPUT, it will only take effect within this area. It can be reversed by a START marker.</td></tr>
<tr><td>START</td><td>Mark the beginning of a section to be processed (without an explicit end).<br/>
Note that the processing will begin AFTER the end of the match.<br/>
If this marker is placed inside an area marked by SKIP, INCLUDE or OUTPUT,
it will only take effect within this area. It can be reversed by a START marker.</td></tr>
<tr><td>OUTPUT_START</td><td>Mark the beginning of a section to be outputted (without an explicit end).<br/>
Will only actually output if processing is stopped.<br/>
Stopping needs to be marked separately (via a STOP marker).<br/>
Note that the output will begin at the beginning of the match.<br/>
If this marker is placed inside an area marked by OUTPUT, it will only take effect within this area. It can be reversed by a OUTPUT_STOP marker.</td></tr>
<tr><td>OUTPUT_STOP</td><td>Mark the end of a section to be outputted (without an explicit beginning).<br/>
Starting the processing needs to be marked separately.<br/>
Note that the output will stop at the end of the match.<br/>
If this marker is placed inside an area marked by OUTPUT, it will only take effect within this area. It can be reversed by a OUTPUT_START marker.</td></tr>
</table>
<p>The text marked for raw output will only be included if the output template explicitly includes it using the <tt>precedingRawOutput</tt> field (as is the case for the default templates). More information can be found in the <a href="#outputTemplate">output template</a> section.</p>

<div class="info"><b>Default behaviour for processing: </b> By default, Talismane will assume that the input file/stream should be processed from the very beginning. If this is not the case (e.g. for an XML file), the user should set the parameter <tt>processByDefault=false</tt>.</div>

<h3>Text marker filter examples</h3>
<ul>
<li>To skip the XML tag <tt>&lt;skip&gt;</tt> and its contents:</li>
<pre>RegexMarkerFilter	SKIP	&lt;skip&gt;.*&lt;/skip&gt;</pre>
<li>To skip the XML tag <tt>&lt;b&gt;</tt>, but not its contents:</li>
<pre>RegexMarkerFilter	SKIP	&lt;b&gt;
RegexMarkerFilter	SKIP	&lt;/b&gt;</pre>
<li>To skip the text "Figure 2:" at the beginning of a paragraph. Note that the "\n" character is used to enforce the start-of-paragraph constraint, and we explicitly indicate that the group to be marked is group 1:</li>
<pre>RegexMarkerFilter	SKIP	\n(Figure \d+:)	1</pre>
<li>To include the text INSIDE the XML tag <tt>&lt;text&gt;</tt>:
<pre>RegexMarkerFilter	INCLUDE	&lt;text&gt;(.*)&lt;/text&gt;	1</pre>
<li>To mark the text inside the XML tag <tt>&lt;marker&gt;</tt> for output along with Talismane's analysis. Note that the output will be placed just prior to the token closest to the marker. Note that the token itself is included in the output:</li>
<pre>RegexMarkerFilter	OUTPUT	&lt;marker&gt;.*&lt;/marker&gt;</pre>
<li>Same as above, but excluding the marker tag itself from the output:</li>
<pre>RegexMarkerFilter	OUTPUT	&lt;marker&gt;(.*)&lt;/marker&gt;	1</pre>
<li>To replace a double-newline by a sentence break, and a single newline by a space, except when the line ends with a hyphen. Note that the regex below handles correctly both Unix, Windows and Mac OS9- newline characters:</li>
<pre>RegexMarkerFilter SKIP,SENTENCE_BREAK	(\r\n|[\r\n]){2}	0
RegexMarkerFilter SPACE	[^-\r\n](\r\n|[\r\n])	1</pre>
<li>To replace any occurrence of <tt>&amp;eacute;</tt> by é:</li>
<pre>RegexMarkerFilter	REPLACE	&amp;eacute;	é</pre>
<li>To start processing when we reach the XML tag <tt>&lt;text&gt;</tt>:</li>
<pre>RegexMarkerFilter	START	&lt;text&gt;</pre>
<li>To stop processing when we reach the XML tag <tt>&lt;/text&gt;</tt>:</li>
<pre>RegexMarkerFilter	STOP	&lt;/text&gt;</pre>
<li>To start outputting raw text when we reach the XML tag <tt>&lt;marker&gt;</tt>:</li>
<pre>RegexMarkerFilter	STOP,OUTPUT_START	&lt;marker&gt;</pre>
<li>To stop outputting raw text when we reach the XML tag <tt>&lt;/marker&gt;</tt>:</li>
<pre>RegexMarkerFilter	START,OUTPUT_STOP	&lt;/marker&gt;</pre>
</ul>
