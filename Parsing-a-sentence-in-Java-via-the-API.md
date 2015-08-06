Ok, this is not particularly pretty as it stands in the current version of Talismane, but fairly straightforward. Here's an example. I'll try to make it prettier for a future version!

First, download the languagepack you want from the releases.
Then:

<code>
	import java.io.File;
	import java.util.HashMap;
	import java.util.List;
	import java.util.Map;

	import com.joliciel.talismane.GenericLanguageImplementation;
	import com.joliciel.talismane.TalismaneConfig;
	import com.joliciel.talismane.TalismaneService;
	import com.joliciel.talismane.TalismaneServiceLocator;
	import com.joliciel.talismane.parser.DependencyNode;
	import com.joliciel.talismane.parser.ParseConfiguration;
	import com.joliciel.talismane.parser.Parser;
	import com.joliciel.talismane.posTagger.PosTagSequence;
	import com.joliciel.talismane.posTagger.PosTagger;
	import com.joliciel.talismane.tokeniser.TokenSequence;
	import com.joliciel.talismane.tokeniser.Tokeniser;

	public class TalismaneAPITest {

		public static void main(String[] args) {
			String languagePackPath = args[0];
			String text = "J'ai mangé trois pommes et une banane.";
			TalismaneServiceLocator talismaneServiceLocator = TalismaneServiceLocator.getInstance("");
			TalismaneService talismaneService = talismaneServiceLocator.getTalismaneService();
			GenericLanguageImplementation languageImplementation = GenericLanguageImplementation.getInstance("");
			File languagePackFile = new File(languagePackPath);
			languageImplementation.setLanguagePack(languagePackFile);
			Map<String,String> argMap = new HashMap<String, String>();
			argMap.put("command", "analyse");
			argMap.put("startModule", "tokeniser");
			argMap.put("endModule", "parser");
			TalismaneConfig talismaneConfig = talismaneService.getTalismaneConfig(argMap, languageImplementation);
			Tokeniser tokeniser = talismaneConfig.getTokeniser();
			List<TokenSequence> tokenSequences = tokeniser.tokenise(text);
			PosTagger posTagger = talismaneConfig.getPosTagger();
			PosTagSequence posTagSequence = posTagger.tagSentence(tokenSequences.get(0));
			System.out.println(posTagSequence);
			Parser parser = talismaneConfig.getParser();
			ParseConfiguration parseConfiguration = parser.parseSentence(posTagSequence);
			DependencyNode dependencyNode = parseConfiguration.getParseTree();
			System.out.println(dependencyNode);
		}

	}
</code>

You can use the classes PosTagSequence to look at the postags, and the classes ParseConfiguration or DependencyNode to look at the parse. DependencyNode might be a bit more natural to work with, as it represents a tree structure (in this case anchored at the sentence root).