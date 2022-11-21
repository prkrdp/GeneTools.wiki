## Restricting Apparel Based on Body Types
This mod restricts all apparel to only be worn by pawns with a body type allowed by them. Apparel restrictions are applied in the apparel's ThingDef with the following mod extension:

    <modExtensions>
    		<li Class="GeneTools.GeneToolsApparelDef">
    			<allowedBodyTypes>
    				<li>MyCustomBodyTypeDefName</li>
    			</allowedBodyTypes>
    		</li>
    </modExtensions>
   By default, all apparel is patched by this mod to allow the vanilla body types. So, what if you don't want your custom apparel to be worn by pawns with vanilla bodies? You would need to force the apparel to only use your body with the following:
   
    <modExtensions>
    		<li Class="GeneTools.GeneToolsApparelDef">
    			<allowedBodyTypes>
    				<li>MyCustomBodyTypeDefName</li>
    			</allowedBodyTypes>
    			<forcedBodyTypes>
    				<li>MyCustomBodyTypeDefName</li>
    			</forcedBodyTypes>
    		</li>
    </modExtensions>
Note that you must both allow and force the body type. If the apparel has any "allowed" bodies (and all bodies are patched to allow vanilla bodies), then any pawn whose body type is not in that whitelist will not be allowed to wear that apparel. `<forcedBodyTypes>` is like a second whitelist that will block even allowed body types if they are not in it.

## Restricting Apparel Based on Body Types

Now when it comes to head types it works the exact same as the bodies, you would just replace `</allowedBodyTypes>` / `<forcedBodyTypes>` with `</allowedHeadTypes>` / `<forcedHeadTypes>` etc. 
The mod should only restrict apparel by head types if it actually covers the head, so don't worry about that.  Chances are, your custom head type will not be different enough from vanilla heads that you don't want it to wear hats, and in that case you're going to want to patch ALL apparel to allow your heads. You can do that like so:

    <Operation Class="PatchOperationAdd">
    	<xpath>/Defs/ThingDef[defName= *]/modExtensions/li[@Class="GeneTools.GeneToolsApparelDef"]/allowedHeadTypes</xpath>
    	<value>
    		<li>MyCustomHeadType1DefName</li>
    		<li>MyCustomHeadType2DefName</li>
    		<li>MyCustomHeadType3DefName</li>
    	</value>
    </Operation>
   
The `[defName= *]`bit is what makes the patch apply to all apparel (this includes modded apparel) 
## Allowing Vanilla Apparel for Custom Bodies
There are two ways of going about this. If your custom body is similar enough to a vanilla body type that it could use that body's textures, you can assign that vanilla body as a "substitute body" by adding the following in your custom bodyTypeDef:

    <modExtensions>
    		<li Class="GeneTools.GeneToolsBodyTypeDef">
    			<substituteBody>Thin</substituteBody>
    		</li>
    </modExtensions>
That code would use the apparel textures for the "Thin" body type for any apparel that does not allow your custom body.

Now, let's say you have drawn custom textures for an apparel to fit your custom body, and made sure you placed them in the proper path. You need to patch that apparel to allow your body. You can do that with the following simple patch:

    <Operation Class="PatchOperationAdd">
    <xpath>/Defs/ThingDef[defName="Apparel_Parka"]/modExtensions/li[@Class="GeneTools.GeneToolsApparelDef"]/allowedBodyTypes</xpath>
        <value>
        	<li>MyCustomBodyTypeDefName</li>
        </value>
    </Operation>

That patch will allow your body to wear a parka. If you have drawn textures for multiple different apparels, like the parka and the t-shirt, rather than making multiple patches and just changing the def name you could replace `defName="Apparel_Parka"`with `defName="Apparel_Parka" or defName="Apparel_BasicShirt"`etc. and patch as many as you need all at once. Remember NOT to patch apparel to allow your custom body if you have not drawn a custom texture for that apparel, and simply use a substitute body or leave it restricted.