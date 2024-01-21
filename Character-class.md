**alive**: if false, it will not perform actions every turn and would be considered dead by any means.

**trait**: list of string tags which will define this character's personality, like old, artistic, truth-teller, etc.

**resources**: resources this character owns. The resource belongs in a special place called "home".

**commands**: list of commands issued by other characters that may or may not be executed.

**health**: minimum 0, maximum 100. The character dies if this is 0. It slowly decreases over time, faster when the character is hungry or thirsty.

**hunger**: minimum 0, maximum 100. The character does not die if even when it's 0, but their health will decrease quickly. Restored by consuming ration.

**thirst**: similar to hunger. Restored by consuming water.

**reliants**: Characters that this character is responsible for. If they die, this character will be sad. Each of them consumes water and ration every day.

**home**: the name of the place where this character's home is at. Note that the place itself is a public space; the home attached to it is not, and has a unique name "home".

**frozen**: when not zero, this character is performing a task that takes more than one turn. The value is equal to the number of turns left.

**place**: read-only utility property, the place where this character is in. To modify this value, instead modify the characters list under each place class.

**history**: list of actions this character has done.
