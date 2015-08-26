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
   
The Talismane Sentence Detector takes a stream of raw unannotated text as input, and breaks it up into sentences as output.

It is based on a statistical approach, where each potential sentence boundary character is tested and marked as either a true or a false boundary.

Any of the following characters will be considered as a possible sentence boundary:

<tt>. ? ! " ) ] } » — ― ”</tt>

In addition to learned boundaries, the user can define "hard" sentence breaks (e.g. at certain XML tags, or for double newline characters) using [[Text marker filters|Text marker filters]] with the <tt>SENTENCE_BREAK</tt> type.

By default, the newline character is always assumed by the Sentence Detector to be a sentence boundary. This behaviour can be overridden using the newline option, with the values <tt>SENTENCE_BREAK</tt>, <tt>SPACE</tt> or <tt>NONE</tt>. If <tt>SENTENCE_BREAK</tt>, newlines are skipped and replaced by a sentence break (the default behaviour). If <tt>SPACE</tt>, newlines are skipped and replaced by a space. If <tt>NONE</tt>, Talismane does nothing to newlines - the user will have to handle them via text marker filters.
