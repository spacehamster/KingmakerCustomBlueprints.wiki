
# Blueprint Information File

The Blueprint Information File file 'BlueprintInfo.json' lets the mod know which blueprints to load. The file must be placed in `\Steam\steamapps\common\YourGame\Mods\CustomBlueprints\Data\BlueprintInfo.json`.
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
```
* Classes - A list of blueprint files of type `BlueprintCharacterClass` to be added to the class selection
* Races - A list of blueprint files of type `BlueprintRace` to be added to the class selection
* Feats - A list of blueprint files of type `BlueprintFeature` to be added to the basic feat selection
* Register - A list of blueprint files of type `BlueprintScriptableObject` to be made available to the game

# Blueprint Format
```
{
  "$type": "Kingmaker.UnitLogic.Buffs.Blueprints.BlueprintBuff, Assembly-CSharp",
  "m_Flags": "hiddenInUi, stayOnDeath",
  "Stacking": "replace",
  "Frequency": "rounds",
  "FxOnStart": "Resource:ead2b48db5552414a8b63e33683534ac:Prefabs/Abilities/Fascinate00_CasterCycle",
  "FxOnRemove": null,
  "m_AllowNonContextActions": false,
  "m_DisplayName": "LocalizedString:5aec144a-c679-411c-8d0b-4757bb9ec9c5:Fascinate",
  "m_Description": "LocalizedString:9de4eee0-8f9a-4571-bf6b-785248cb2e20:At 6th level, a bard...",
  "m_Icon": {
    "$type": "Sprite",
    "name": "Command",
    "InstanceId": 53576
  },
  "Components": [
    {
      "$id": "1",
      "$type": "Kingmaker.UnitLogic.Buffs.Components.AddAreaEffect, Assembly-CSharp",
      "AreaEffect": "Blueprint:a4fc1c0798359974e99e1d790935501d:FascinateArea",
      "name": "$AddAreaEffect$3a9f707d-03e6-46c7-83b3-68ee5b0c8f86"
    }
  ],
  "m_AssetGuid": "555930f121b364a4e82670b433028728",
  "name": null
}
```
* $type - the C# class name and assembly
* Blueprint Refrence - a string of format `Resource:AssetId:Comment` or `File:path.json:Comment`
* Resource Refrence - a string of format `Resource:AssetId:Comment` or `File:path.json:Comment`
* LocalizedString Reference - a string of format `LocalizedString:Key:Comment` or `CustomString:Key:Comment`
* Unity Object Reference - an object containing the field 'InstanceId':`integer`, `$type` and `name` fields are optional. Used to refrence GameObjects, Sprites, Textures and Materials.
* name - Must be the same name as the blueprint filename without the json suffix. For example file `Data\folder\MyClass.json` must have the name `MyClass`