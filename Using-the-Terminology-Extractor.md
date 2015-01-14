The Talismane Terminology Extractor is currently only available for French.
Efforts are underway to make it more generic so it can apply to any language.

Before starting download Talismane at the following location:

https://github.com/urieli/talismane/releases/download/v2.2.0b/talismane-2.2.0b.zip

Unzip this file into a directory of your choice.

You will also need the French language pack, at:

https://github.com/urieli/talismane/releases/download/v2.2.0b/frenchLanguagePack-2.2.0b.zip

This language pack needs to remain zipped.
Place it in the same directory where you unzipped Talismane (the one containing JAR files).

<h2>Prerequisites</h2>

<ul>
<li>PostgreSQL 9.0+</li>
<li>Java 1.7+</li>
</ul>

The SQL schema can be found at:

https://raw.githubusercontent.com/urieli/talismane/master/talismane_term_extractor/sql/terms_schema.sql

<h2>Syntax analysis</h2>

<pre>
java -Xmx1G -jar talismane-core-2.2.0b.jar languagePack=frenchLanguagePack-2.1.1b.zip command=analyse inFile=input/termTest.txt outFile=output/termTest.tal builtInTemplate=with_location inputEncoding=Cp1252 outputEncoding=UTF8
</pre>

<h2>Terminology extraction</h2>

<pre>
java -Xmx1G -jar talismane-term-extractor-2.2.0b.jar command=extract inFile=output/termTest.tal encoding=UTF8 databaseProperties=conf/jdbc-terms.properties depth=3 projectCode=termTest1
</pre>

<h2>Terminology viewing and selection</h2>

<pre>
java -Xmx500M -jar talismane-term-viewer-2.2.0b.jar
</pre>

