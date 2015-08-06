![Talismane Logo](https://github.com/urieli/talismane/blob/gh-pages/pics/TalismaneLogo300px.png)

# Welcome to the Talismane wiki!

This wiki is meant to provide additional information and how-tos for certain tasks imperfectly described in the [Talismane documentation](http://urieli.github.io/talismane/). Much more detailed information about Talismane can also be found in [Assaf Urieli](http://w3.erss.univ-tlse2.fr/index.jsp?perso=urieli)'s PhD thesis. 

<h2>Quick Start</h2>
To analyse a text file in French, download the latest Talismane release at:
https://github.com/urieli/talismane/releases

You need two files:
<ul>
<li>talismane-X.X.X.zip</li>
<li>frenchLanguagePackvX.X.X.zip</li>
</ul>

Unzip the file talismane-X.X.X.zip, but not frenchLanguagePackvX.X.X.zip, which you must copy into the folder where talismane-X.X.X.zip was unzipped.

The command is then:
<pre>
java -Xmx1G -jar talismane-core-X.X.X.jar languagePack=frenchLanguagePack-X.X.X.zip command=analyse encoding=UTF8 inFile=data/frTest.txt outFile=data/frTest.tal
</pre>

<h2>Topics</h2>
* [[Training a Pos-Tagger|Training-a-Pos-Tagger]]
* [[Using the Terminology Extractor|Using-the-Terminology-Extractor]]
* [[Running Talismane in Client/Server mode|Running-Talismane-in-Client-Server-mode]]
* [[Converting to and from Standoff format|Converting-to-and-from-Standoff]]
* [[Parsing a sentence in Java via the API|Parsing a sentence in Java via the API]]