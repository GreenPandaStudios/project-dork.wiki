# Quest Structure
> Before creating your own quest, it is paramount that you understand how quests are structured in Project Dork. You must understand Maps, their structure, and how these components communicate to create a quest.
## Maps
> Maps are the most important concept to grasp before writing a quest in Project Dork. You may think of a Map as a container. Inside this container, we place boxes called Rooms, and inside these boxes, we place Items that we can use to interact with. We then connect these rooms with gates that may be locked and unlocked with various items. These gates are known as Doorways. Remember the three elements of a Project Dork quest: [Rooms](https://github.com/GreenPandaStudios/project-dork/wiki/Writing-Your-Own-Quests#rooms), [Items](https://github.com/GreenPandaStudios/project-dork/wiki/Writing-Your-Own-Quests#items), and [Doorways](https://github.com/GreenPandaStudios/project-dork/wiki/Writing-Your-Own-Quests#doorways).
> ### Rooms
> ### Items
> ### Doorways

## Turn Manager

# The Quester Language
> "Quester Language" (QL) will feel very similar to users with experience in other programming languages. There are minor syntactical differences and features. The true complexity of a Project Dork quest must come from the creativity of the writer, as QL only requires a few basic commands. The syntax is easy to learn, and once mastered, can be used to create infinitely many quests. Your imagination is the only limit.
>
> All QL commands may be classified into two categories: [Creators](https://github.com/GreenPandaStudios/project-dork/wiki/Writing-Your-Own-Quests/#creators) and [Modifiers](https://github.com/GreenPandaStudios/project-dork/wiki/Writing-Your-Own-Quests/#modifiers).
> # Creators
> A Creator is a QL command that creates one of the key map elements: a room, item, or doorway. These elements must be created before being modified by modifiers. Attempting to modify an element that does not yet exist will result in a compilation error from the dork master.
> > ## `create room <roomName>`
> > > Creates a new room with the provided name.
> > ## `create item <itemName>`
> > > Creates a standard item with the provided name.
> > ## `create healthItem <itemName>`
> > > Creates a new item of the healthItem variety with the provided name.
> > ## `create key <keyName>`
> > > Creates a new item of the key variety with the provided name.
> > ## `create doorway <doorwayName>`
> > > Creates a new doorway with the provided name.
> > * 
> # Modifiers
> A Modifier is a QL command that modifies a previously created element. Rooms, items, and doorways all have specific properties that may be set through these modifiers. Please note that a QL element MUST be created before a modification is attempted.
> > ## Room Modifiers
> > ## Item Modifiers
> > > Item modifiers pertain to all items, including Health Items and Keys.
> > ## Health Item Modifiers
> > ## Key Modifiers
> > ## Doorway Modifiers