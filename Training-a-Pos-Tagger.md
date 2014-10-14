# Training a new pos-tagger model without a lexicon

`java -Xmx1G -jar talismane-lang-vx.x.x.jar command=train module=posTagger locale=fr posTagSet=resources/french/frTagset.txt posTaggerModel=resources/french/models/frPosTagger1.zip inFile=resources/french/corpus/frWikiDisc_v1.0-train.conll logConfigFile=resources/conf/log4j.properties posTaggerFeatures=resources/french/features/posTagger_fr_baseline.txt algorithm=LinearSVM linearSVMEpsilon=0.2 linearSVMCost=0.5 cutoff=1 inputPatternFile=resources/french/formats/frenchPosTagFormat.txt`

posTagSet format:
PosTag	description	OPEN|CLOSED|PUNCTUATION

posTagSet example:
`
SPMRL 2013
fr
ADJ	adjectif	OPEN
ADV	adverbe	OPEN
CC	conjonction de coordination	CLOSED
DET	déteriminant	CLOSED
NC	nom commun	OPEN
NPP	nom propre	OPEN
P	prépostion	CLOSED
PONCT	ponctuation	PUNCTUATION
`

inputPatternFile example:
`\d+\t%TOKEN%\t.*?\t%POSTAG%(\t.*)*`

For training, you can choose linear SVMs (linearSVM), maximum entropy (MaxEnt) or perceptron (Perceptron).
Typically, linearSVM will give the best results, but the model will require a lot more runtime memory. Also, you need to perform a grid search on the epsilon (linearSVMEpsilon) and C (linearSVMCost) parameters to find the best model.
Values to test are: epsilon = 0.01, 0.1, 0.2, 0.5
cost = 0.125, 0.25, 0.5, 1.0, 2.0, 4.0, 8.0

Typical training setups:
algorithm=LinearSVM linearSVMEpsilon=0.2 linearSVMCost=0.5 cutoff=1
algorithm=Maxent iterations=100 cutoff=1

Note that cutoff gives the number of times a features must appear to be included in the model.
For a small corpus, always use 1. For larger corpora, test with values of 1, 2, 5, 10.

