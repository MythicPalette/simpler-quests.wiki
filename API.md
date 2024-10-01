# Introduction
The SimplerQuests API should be relatively easy to use, granting near direct access to some basic functions of the module. All API functions work the same way regardless of the dock style of the tracker.

# Accessing the API.
The API is accessed by the command `window.simplerQuests`. The `window.simplerQuests` object has several sub-objects that categorize the exposed functions to make it easier to interact with.

## .tracker
The .tracker object has three functions that are useable by everyone.
* `.open()` Used to expand/open the tracker.
* `.close()` Used to minimize/close the tracker.
* `.toggle()` Used to toggle the open/closed state of the tracker.

## .quests
The .quest object has three functions that are useable by everyone and a further six that are useable only by the GM.
The three functions that are useable by everyone are:
* `.get(questId)` Takes a quest id as a string and returns the quest data. Note: If the quest is hidden, the function will return null for players to prevent them from gaining access to hidden quests.
* `.getAll()` Gets a complete list of all quests. Note: If the user is not a GM, the returned list will not contain hidden quests.
* `.getQuestIndex(questId)` Takes a quest id as a string and returns a number that indicates the index of a specific quest in the list of quests. Returns -1 if the quest is not found or if the quest is hidden and the user is a player.

The six GM only functions are:
* `.create(data)` Takes a Quest object (see [Quest Data Model](#quest-data-model)). Note that all properties of the object are optional here as any absent keys will be populated with the defaults. This will create and register a new quest in the database. Returns the quest object on success or null on failure.
* `.remove(questId)` Takes a quest id as a string and attempts to remove the quest with that id from the database. Returns true on success.
* `.update(data)` Takes an Quest object (see [Quest Data Model](#quest-data-model)). This object must include the `id` property with the id for the quest you want to update along with any data to be updated. Returns true on success.
* `.createObjective(questId, data)` Takes a quest id as a string and an Objective object (see [Objective Data Model](#objective-data-model)). Appends a quest objective to the end of the objective list. Returns true on success.
* `.removeObjective(questId, objId)` Takes a quest id as a string and an objective id as a string. Removes the objective with the matching id from the quest with the matching id. Returns true on success.
* `.updateObjective(questId, objId, key, value)` Takes four arguments. The first two are the quest and objective id to update. The key is the property of the objective you want to update (see [Objective Data Model](#objective-data-model)). The value is the new value that will be assigned to the given key.

## Quest Data Model
The quest data model is defined as so:
```js
{
  id: string,
  title: string,
  visible: boolean,
  objectives: array,
  viewStyle: string
}
```
`id` Can be any string the user chooses.
`title` Can be any string the user chooses. This is the name of the quest that will be shown in the tracker.
`visible` Boolean value. If true, players can see the quest.
`objectives`: A list of Objective objects (see [Objective Data Model](#objective-data-model)).
`viewStyle`: Must be one of `all|next|complete`. This determines how the objectives are shown to players.

## Objective Data Model
The objective data model is defined as so:
```js
{
  id: string,
  text: string,
  secret: boolean,
  state: integer,
  subs: array
}
```
`id` Can be any string the user chooses.
`text` Can be any string the user chooses. This is the text shown in the tracker.
`secret` Boolean value. If true, the objective is hidden from players and displays as purple for GM.
`state` Integer value. This determines if the objective is marked incomplete, complete, or failed.
    * `0` Incomplete
    * `1` Complete
    * `-1` Failed
`subs` A list of objective objects. This is the list of sub-objectives.

# Examples
`window.simplerQuests.tracker.toggle()` Toggles the tracker window.

`window.simplerQuests.quests.create()` Creates a quest with all default values.

```js
window.simplerQuests.quests.create({
  title: "My Exciting Quest",
  id: "my-exciting-quest",
  objectives: [
    { text: "Talk to the Mysterious Man" },
    { text: "Return the dagger."},
    { text: "Defeat the thugs", secret: true}
  ]
});
```
This will create a quest named "My Exciting Quest" with the id "my-exciting-quest" with three objectives, one of which is a secret.

To delete the quest with the id "my-exciting-quest" we can use:
`window.simplerQuests.quests.remove("my-exciting-quest");`

As a more advanced example:
```js
// Get the quest from the database.
let quest = window.simplerQuests.quests.get("my-exciting-quest");

// You can update anything except the ID. Changing the ID
// will require the quest be saved as an entirely new one.
// Here we are just going to show the quest to players.
quest.visible = true;

// Maybe we want to update any objectives that say
// "Mysterious Man" because the players know his name now.
quest.objectives.forEach(o => o.text = o.text.replace("Mysterious Man", "Briff'naer"));

// Don't forget to update the database.
window.simplerQuests.quests.update(quest);
```