You may wish to run Talismane in client/server mode. In this mode, Talismane loads all resources ahead of time, and then listens on a given port. Whenever any text arrives on this port, Talismane analyses it, and sends the analysis as a response.

Before starting, follow the instructions in [[Setup]].

Open a Console, navigate to the Talismane directory, and type the following command:
<pre>
java -Xmx2G -Dconfig.file=talismane-fr-X.X.X.conf -jar talismane-core-X.X.X.jar --analyse --sessionId=fr --mode=server --encoding=UTF-8
</pre>

Note: on Linux, you may wish to follow the command with the ampersand symbol, in order to return immediately to the console. In this case, you'll have to kill the server later using kill.

By default, Talismane listens on port 7272. If you want to listen on another port, add the option port=xxxx.

Now, navigate to the same directory in another command prompt, and enter:
<pre>
java -Xmx1G -jar talismane-examples-X.X.X.jar TalismaneClient localhost 7272
</pre>

Type as many sentences as you like (note that a Windows console might not handle accents very well). When you're finished, type a carriage return without any text. At this point, the server will analyse the sentences.

You can try the same command several times, showing that the server is in listening mode.

The source code can be found at: [TalismaneClient.java](https://github.com/joliciel-informatique/talismane/blob/master/talismane_examples/src/main/java/com/joliciel/talismane/examples/TalismaneClient.java)

Note in this client that the characters added (\f\f\f) tell Talismane to perform the analysis immediately: otherwise, it waits for a certain number of characters in the input stream before beginning the analysis, in order to be able to apply any filters.

You can write your own client based on this code.
