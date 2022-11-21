## Preventing Your Custom Body and Head Textures from Being Colored
Maybe you've drawn some pretty textures for your custom body and have already colored it, so you don't want them to be colored by your pawn's skin color. Simply add the following mod extension to your bodyTypeDef:

    <modExtensions>
    	<li Class="GeneTools.GeneToolsBodyTypeDef">
    		<colorBody>false<colorBody>
    	</li>
    </modExtensions>
and for heads put this similar mod extension in your headTypeDef:

    <modExtensions>
    	<li Class="GeneTools.GeneToolsHeadTypeDef">
    		<colorHead>false<colorHead>
    	</li>
    </modExtensions>
   
And that's it. If you do this I would recommend that you use the gene that you assign these body/head types to also assign a skin color to match your textures. You want to make sure any cat ears that get slapped on your xeno match!

## Using Texture Masks on Bodies and Heads
Texture masks are a great tool to allow you to make parts of your body or head get tinted by skin or hair color without coloring the whole thing. Apparel sometimes uses this method to color parts with the color of the material used to make it.

To mask a texture you need to make a new image with the original texture's name followed just by 'm'. So to color "CustomBody_south" create "CustomBody_southm" and put it in the same directory. In this new texture, draw pure red rgb(255,0,0) to tint a portion with skin color, pure green rgb(0,255,0) to tint with hair color, or pure black rgb(0, 0, 0) to not tint an area at all. 

To use this for your body, add this mod extension to your bodyTypeDef:

     <modExtensions>
    		<li Class="GeneTools.GeneToolsBodyTypeDef">
    			<useShader>true</useShader>
    		</li>
    </modExtensions>
and for heads it's very similar:

    <modExtensions>
    		<li Class="GeneTools.GeneToolsHeadTypeDef">
    			<useShader>true</useShader>
    		</li>
    </modExtensions>
