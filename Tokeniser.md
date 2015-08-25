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
   
A <b>token</b> is a single syntaxic unit. While the vast majority of tokens are simply words, there can be exceptions: for example, in English, the two words "of course" could be considered a single token, while in French, the single word "au" is typically considered to be composed of two tokens, "à" and "le". The Talismane Tokeniser takes a sentence as input, and transforms it into a sequence of tokens as output.

Talismane allows for two tokenisers:
* a simple tokeniser: based only on rules considered via regex
* a pattern tokeniser: supervised machine learning approach, able in some cases to distinguish between ambiguous tokenisations

The simple tokeniser tokenises based on a series of regular expressions, via the TokenRegexFilter class.

# The pattern tokeniser

The pattern tokeniser combines a pattern-based approach with (optionally) a statistical approach. The patterns are language specific, and define character sequences that need to be checked for tokenisation. They ensure that only areas where any doubt exists concerning the tokenisation are actually tested statistically. It can also accept regex based rules.

An <b>atomic token</b> is defined as a contiguous character string which is either a single separator, or contains no separators.
The list of separators considered for this definition is as follows:

<tt>! " # $ % & ' ( ) * + , - . / : ; < = > ? @ [ \ ] ^ _ ` { | } ~ « » ‒ – — ―‛ “ ” „ ‟ ′ ″ ‴ ‹ › ‘ ’ *</tt> as well as the various whitespace characters: the space bar, the tab character, the newline, etc.

Thus, a text such as the following:

<pre>A-t-elle mangé de l'avoine ?</pre>

Will be separated into the following atomic tokens:
<pre>[A][-][t][-][elle][ ][mangé][ ][de][ ][l]['][avoine][ ][?]</pre>

The pattern tokeniser's role is to determine, for the interval between any two atomic tokens, whether it is separating or non-separating.

It assigns a default decision to each interval, unless the text within the interval matches a certain pattern. The default values are provided for each separator. If no value is provided, it is assumed the separator separates from both tokens before and after it. Otherwise, the following values can be provided:

<ul>
<li>IS_NOT_SEPARATOR: is connected to both the previous and next atomic tokens (e.g. for French, the dash <tt>-</tt>)</li>
<li>IS_SEPARATOR_AFTER: is connected to the previous atomic token, but separated from the next one (e.g. for French, the apostrophe <tt>'</tt> as in "l'avoine"</li>
<li>IS_SEPARATOR_BEFORE: is separated from the previous atomic token, but separated from the next one (as in the case of "-t-elle" in French)</li>
</ul>

Talismane's PatternTokeniser takes a configuration file in the specific format to list the default separator decisions and the patterns that can override these decisions.
First, the file contains a line for each default decision, followed by the separators to which it applies.
All other separators are assumed to separate tokens on both sides (IS_SEPARATOR)

Next, it should contain a list of patterns, using a syntax very similar to the Java pattern class, but somewhat modified - see the <tt>com.joliciel.talismane.tokeniser.patterns.TokenPattern</tt> class for details.

Optionally, each pattern can be preceded by a user-friendly name and a tab. Any line starting with a # is ignored.

For example, the following file could define patterns for French:

<pre>
# Default decisions for separators
IS_NOT_SEPARATOR -
IS_SEPARATOR_AFTER '
IS_SEPARATOR_BEFORE
# List of patterns
ellipses	\.\.\.
Mr.	\D+\.[ ,\)/\\]
-t-elle	.+-t-(elle|elles|en|il|ils|on|y)
-elle	(?!t\z).+-(ce|elle|elles|en|il|ils|je|la|le|les|leur|lui|moi|nous|on|toi|tu|vous|y)
-t'	.+-[mt]'
celui-ci	(celui|celle|ceux|celles)-(ci|là)
^celui-ci	(?!celui\z|celle\z|ceux\z|celles\z).+-(ci|là)
1 000	\d+ \d+
1,000	\d+,\d+
1.000	\d+\.\d+</pre>