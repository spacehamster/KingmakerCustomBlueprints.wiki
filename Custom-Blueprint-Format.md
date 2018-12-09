
# Blueprint Information File

Create an information file 'BlueprintInfo.json' so that Custom Blueprints knows which blueprints to load. The file must be placed in '\Steam\steamapps\common\YourGame\Mods\CustomBlueprints\Data\BlueprintInfo.json'.
```
{
  "Classes": [
    "File:MyClass.json"
  ],
  "Races": [
    "File:MyRace.json"
  ],
  "Feats": [
    "File:MyFeat.json"
  ],
  "Register": [
    "File:MyBlueprint.json"
  ]
}
* Classes - A list of `BlueprintCharacterClass` to be added to the class selection
* Races - A list of `BlueprintRace` to be added to the class selection
* Feats - A list of `BlueprintFeature` to be added to the basic feat selection
* Register - A list of `BlueprintScriptableObject` to be made available to the game
```
