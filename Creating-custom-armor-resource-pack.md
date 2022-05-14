## **Custom armor resource pack**
***

Most of the custom armors are broken in Epic Fight. This is because Epic Fight uses its own model not only for entities but also for armors. Hopefully, Epic Fight has a model generation algorithm based on the custom armor but sometimes, the result is changed in a bad way. This is the guideline for mod pack makers to make the custom armors visually flawless without tweaking a code.

## **Making visually flawless armor by armor debugging mode**
***
In Minecraft, you can enable the armor debugging mode by pressing F3+Y. This will create an armor model for every frame to check the result of the model generation algorithm. But it could drop the fps seriously, so I don't recommend turning on this function in normal situations.

![image](https://user-images.githubusercontent.com/79469058/168334604-6542eff4-c77e-4ef2-a71a-79ddeef91a9a.png)

_This message will be shown when you toggle the armor debugging mode._

## **Exporting the models as resource pack**
***
In the mod config screen. You can see the "Export Armor Models" button. It will export all generated armor models in the cache as the resource pack. Then, apply the resource pack and you don't have to debug the armor models every time you launch Minecraft.

![image](https://user-images.githubusercontent.com/79469058/168339170-1965ad10-eb2a-4ab4-919e-3f5d5b0480fd.png)

## **Alternative way if the previous solution doesn't work**
***

There are custom armors that not be fixed even when using the debug mode. This is because there are various ways to render the custom armor. You can choose the alternative way at least to make them visible.

First, you have to make them use a default model. You can create your own armor model under the,

## assets/`modid`/animmodels/armor/`item_name.json`

In the json file, type this to assign the default model for the armor.

```
{
	"parent": "epicfight:armor/model_name"
}
```
Allowed model_names are: `helmet_default, chestplate_default, leggings_default, boots_default`

Then you can modify the texture of the custom armor to match the default model's texture format.

![sample](https://user-images.githubusercontent.com/79469058/168444508-f1fb4ebe-5949-40ca-9015-7e920f1e6508.png)

_The vanilla armor model's texture mapping_

Next, save your textures but it should avoid overriding the existing texture because it can mess up the vanilla model. Instead, you should save your texture under the path: assets/modid/`existing_path`/epicfight/`texturename`
For example, let's suppose a path "assets/minecraft/textures/models/armor/iron_layer_1.png". It will turn into "assets/minecraft/textures/models/armor/epicfight/iron_layer_1.png"

## **Giving transparency to the custom armors**
***

Some custom armors have transparency in their texture. You can make them transparent in battle mode by adding some lines.

```
{
	"render_preoperties": {
		"transparent": true
	},
        ...
}
```