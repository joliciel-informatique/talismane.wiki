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

<p>The Talismane Pos-Tagger takes a sequence of tokens (forming a sentence) as input, and adds a part-of-speech tag to each of these tokens as output, along with some additional sub-specified information (lemma, morpho-syntaxic details). It combines a statistical approach based on the use of a probabilistic classifier with a linguistic approach via the features used to train the classifier and the symbolic rules used to override the classifier.</p>

<p>The Pos-Tagger takes a token within a sequence of tokens representing the sentence, and assigns it a pos-tag. The <a href="#tagset">tagset</a> is fixed by the statistical model, which has to be trained to produce results in a particular tagset. Changing the tagset thus involves the following steps:</p>
<li>defining the tagset in a file with a specific format</li>
<li>mapping the morpho-syntaxic categories found in the training corpus to tags in the tagset, using a file in a specific format. Note that this is a many-to-many mapping.</li>
<li>mapping the morpho-syntaxic categories found in the lexicon to tags in the tagset, using a file in a specific format. Note that this is a many-to-many mapping.</li>
<li>possibly, rewriting pos-tagger features and/or rules to refer to the new set of postags</li>
<li>retraining the pos-tagger's statistical model</li>
<li>possibly, rewriting parser features to refer to the new set of postags</li>
<li>retraining the parser's statistical model</li>
<p>The pos-tagger allows for rules that bypass the statistical model. Writing a new set of rules is described <a href="#rulesFile">here</a>.</p>