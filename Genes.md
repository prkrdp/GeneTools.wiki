## Using a Gene to Force Custom Bodies
Use the following mod extension in your GeneDef to force a custom body type:

    <modExtensions>
    	<li Class="GeneTools.GeneToolsGeneDef">
    		<forcedBodyTypes>
    			<li>MyBodyTypeDefName</li>
    		</forcedBodyTypes>
    	</li>
    </modExtensions>
   And if you'd like your body to be different if your pawn is a female:
   
    <modExtensions>
    	<li Class="GeneTools.GeneToolsGeneDef">
    		<forcedBodyTypesFemale>
    			<li>MyFemaleBodyTypeDefName</li>
    		</forcedBodyTypesFemale>
    		<forcedBodyTypes>
    			<li>MyBodyTypeDefName</li>
    		</forcedBodyTypes>
    	</li>
    </modExtensions>
   But these body types will only be applied to adults. If you would like to use custom bodies for kiddos as well, then you'll need the following:
   
    <modExtensions>
    	<li Class="GeneTools.GeneToolsGeneDef">
	    	<forcedBodyTypesChild>
    			<li>MyChildBodyTypeDefName</li>
    		</forcedBodyTypesChild>
    		<forcedBodyTypesFemale>
    			<li>MyFemaleBodyTypeDefName</li>
    		</forcedBodyTypesFemale>
    		<forcedBodyTypes>
    			<li>MyBodyTypeDefName</li>
    		</forcedBodyTypes>
    	</li>
    </modExtensions>
   ## Using a Gene to Force Custom Heads
   Now this can be done without this mod using `<forcedHeadTypes>`but if you'd like custom heads to change for ladies or children, it's pretty straightforward. Do the exact same as you would for custom body types, but replace `<forcedBodyTypes>` with `<forcedHeadTypes>`and `<forcedBodyTypesFemale>` with `<forcedHeadTypesFemale>`etc.