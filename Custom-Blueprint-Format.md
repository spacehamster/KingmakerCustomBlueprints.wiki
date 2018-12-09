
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
  "$type": "Kingmaker.Blueprints.Classes.BlueprintCharacterClass, Assembly-CSharp",
  "LocalizedName": "LocalizedString:7a352f17-99e1-4738-aca0-19fd7763d74c:Wizard",
  "LocalizedDescription": "LocalizedString:01fd67a3-6145-4d62-af78-df6fee7c7e18:While universalist w...",
  "m_Icon": null,
  "SkillPoints": 2,
  "HitDie": "d6",
  "HideIfRestricted": false,
  "PrestigeClass": false,
  "BaseAttackBonus": "Blueprint:0538081888b2d8c41893d25d098dee99:BABLow",
  "FortitudeSave": "Blueprint:dc0c7c1aba755c54f96c089cdf7d14a3:SavesLow",
  "ReflexSave": "Blueprint:dc0c7c1aba755c54f96c089cdf7d14a3:SavesLow",
  "WillSave": "Blueprint:ff4662bde9e75f145853417313842751:SavesHigh",
  "Progression": "Blueprint:02f3049806dbf62459259ea8cae8f715:WizardProgression",
  "Spellbook": "Blueprint:5a38c9ac8607890409fcb8f6342da6f4:WizardSpellbook",
  "ClassSkills": [
    "skillKnowledgeArcana",
    "skillKnowledgeWorld",
    "skillLoreNature",
    "skillLoreReligion"
  ],
  "IsDivineCaster": false,
  "IsArcaneCaster": true,
  "Archetypes": [
    "Blueprint:17b26d5302cd3e243a281a0beec6256b:ArcaneBomberArchetype",
    "Blueprint:55a8ce15e30d71547a44c69bb2e8a84f:ThassilonianSpecialistArchetype",
    "Blueprint:f43c78692a4e10d43a38bd6aedf53c1b:ScrollmasterArchetype"
  ],
  "StartingGold": 411,
  "StartingItems": [
    "Blueprint:511c97c1ea111444aa186b1a58496664:StandardLightCrossbow",
    "Blueprint:aa514dbf4c3d61f4e9c0738bd4d373cb:StandardDagger",
    "Blueprint:63caf94a780472b448f50d0bc183c38f:ScrollOfMagicMissile",
    "Blueprint:e8308a74821762e49bc3211358e81016:ScrollOfMageArmor",
    "Blueprint:fbf7f9d21c12146479a5c261743afbde:ScrollOfExpeditiousRetreat",
    "Blueprint:63caf94a780472b448f50d0bc183c38f:ScrollOfMagicMissile"
  ],
  "PrimaryColor": 27,
  "SecondaryColor": 2,
  "EquipmentEntities": [],
  "MaleEquipmentEntities": [
    "Resource:b311bff12e995a5479bdcf3027eaa56f:Meshes&EE/Male/ClassOutfit/Wizard/EE_Wizard_M_Colorize",
    "Resource:eb9dbf70a193e2d478484e747fe7291d:Meshes&EE/Accessories/EquipmentEntitites/EE_WizardAccesories_M_Colorize"
  ],
  "FemaleEquipmentEntities": [
    "Resource:47e4fc4fc0b85e74583e85409e5ebb81:Meshes&EE/Female/ClassOutfit/Wizard/EE_Wizard_F_Colorize",
    "Resource:fd0dd369e1f212a4ab6178e480d45877:Meshes&EE/Accessories/EquipmentEntitites/EE_WizardAccesories_F_Colorize"
  ],
  "RecommendedAttributes": [
    "intelligence"
  ],
  "NotRecommendedAttributes": [
    "strength",
    "charisma"
  ],
  "DefaultBuild": "Blueprint:f75b7868dd11fb04f83ca94f9f8cc957:PrebuildWizardFeatureList",
  "Components": [
    {
      "$id": "1",
      "$type": "Kingmaker.Blueprints.Classes.Prerequisites.PrerequisiteNoClassLevel, Assembly-CSharp",
      "CharacterClass": "Blueprint:4cd1757a0eea7694ba5c933729a53920:AnimalClass",
      "Group": "all",
      "name": "$PrerequisiteNoClassLevel$d35fc485-b844-4a69-83f4-d11af3974923"
    }
  ],
  "m_AssetGuid": "ba34257984f4c41408ce1dc2004e342e",
  "name": null
}
```