To projectivise a non-projective corpus, you can run the following command:

<pre>
java -Xmx1G -Dconfig.file=examples/french/conf/fr-train-eval-no-lex.conf -jar talismane-extensions-X.X.X.jar --projectify --sessionId=fr --inFile=examples/french/corpus/frWikiDisc_v1.1-train.conll --outFile=corpus/frWikiDisc_v1.1-train_proj.conll --nonProjectiveSuffix="-nproj" --logConfigFile=data/conf/logback.xml
</pre>

Note that in this example, the projectivised arcs will have the `-nproj` suffix added.