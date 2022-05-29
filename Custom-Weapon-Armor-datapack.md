# Making the pack.mcmeta file

First, you'll need to create a pack.mcmeta by making a normal txt file and renaming it to pack.mcmeta (make sure filename extensions are turned on).

After that edit it and add these lines of code for your datapack to work.
```JSON
{
	"pack":{
		"pack_format":6,
		"description":"A short description on your pack"
		}
}
```

## pack_format Values

| Version | Value |
| ------------- | ------------- |
| 1.16.2–1.16.5 | 6 |
| 1.17.x | 7 |
| 1.18.2 | 9 |

# Making the folder path

You'll need to make a series of folders with the following names. Every folder or file needs to be inside of the last one.

data -> "modid" -> capabilities -> "type" -> "registrynames".json

***

`modid`: You'll find the modid by using a zip program like 7-zip and clicking "open archive" on the mod that you want to make compatible.
From there you'll open the data folder and then there'll be the name, which you'll name the "modid" folder.

`type`: Either `weapons` or `armors`

`registrynames`: When you're in game, you can press F3+H to turn on Advanced Tooltips to see the registry name of the item you want to configure.
> 
> ![2022-05-29_16 48 36](https://user-images.githubusercontent.com/86358160/170875930-7bae2b88-2aa1-41fe-a59b-5de4027e563f.png)
> 
> ![2022-05-29_16 51 08](https://user-images.githubusercontent.com/86358160/170876568-5838849a-f578-42ae-8d50-f24fb3f9df6d.png)
> 
> ### You'll need to make a txt file with only the outlined text + `.json`

# Creating the Json file

## Weapon file

> Here's a simple example of a sword config:
> 
> ```JSON
> {
> 	"type": "sword",
> 	"attributes": {
> 		"common": {
> 			"armor_negation": 0.0,
>				"impact": 1.1,
> 			"max_strikes": 1
> 		}
> 	}
> }
> ```

## one-/two-handed weapon file

> Here's a example of a spear config with both one handend and two handed attrbutes:
> 
> ```JSON
> {
> 	"type": "spear",
> 	"attributes": {
> 		"one_hand": {
> 			"armor_negation": 8.0,
>				"impact": 1.9,
> 			"max_strikes": 1
> 		},
> 		"two_hand": {
> 			"armor_negation": 0.0,
>				"impact": 1.3,
> 			"max_strikes": 3
> 		}
> 	}
> }
> ```

`type`: Which animations it should use. Available Type Values:

| Type | Style Info |
| ---------- | ---------- |
| axe | One Handed |
| fist | Duel Wielding |
| hoe | One Handed |
| pickaxe | One Handed |
| shovel | One Handed |
| sword | Duel Wielding |
| spear | One Handed/Two Handed |
| greatsword | Two Handed |
| katana | Two Handed |
| tachi | Two Handed |
| longsword | Two Handed |
| dagger | Duel Wielding |
| bow | Two Handed |
| crossbow | Two Handed |
| trident | One Handed |
| shield | Duel Wielding |

One Handed: Can only be used if held in the mainhand.

Two Handed: Can only be used if held in the mainhand and disable the offhand function.

Duel Wielding: Can be used in the offhand if the same type of weapon is held in the mainhand.

***

`attributes`: This decides if the weapon should have different stats when something is held in the off-hand
* `common`: If the weapon should have the same stats regardless if something is held in the off-hand or if the weapon type has the two handed restriction.

* `one_hand/two_hand`: If the weapon type doesn't have the two handed style, then they can be set to have different stats, when something is held in the off hand or not.

***

### The next few attribute values are added to their base values.

`armor_negation`: This percentage won't decrease the total damage by defense points. (base value: 0.0)

`impact`: This attribute will increase the total stun time of the hit target. (base value: 0.5)

`max_strikes`: The maximum number of hittable enemies per swing. (base value: 1.0)

`damage_bonus`: This attribute will increase the damage. (base value: 0.0)

`speed_bonus`: This attribute will increase the attack speed. (base value: 0.0)

***


## Armor file

> Here's a simple example of a armor config:
> 
> ```JSON
> {
> 	"attributes": {
> 		"stun_armor":1.5,
> 		"weight":8.2
> 	}
> }
> ```

`stun_armor`: This attribute will increase the time between stuns.

`weight`: This attribute shortens the stun time when hit, but increases the stamina consumption of skills and decreases attack speed. Items with high attack speed will be affected more.

***

## The Youtube Tutorial for thoese who don't want to read

https://www.youtube.com/watch?v=JNpahwjriac&t=33s