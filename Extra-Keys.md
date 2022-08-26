# This is a guide on how to use extra keys.

## Controls
* 1 Key: Space
* 2 Keys: ←, →
* 3 Keys: ←, Space, →
* 4 Keys: Your Choice
* 5 Keys: ←, ↓, Space, ↑, →
* 6 Keys: S, D, F, J, K, L
* 7 Keys: S, D, F, Space, J, K, L
* 8 Keys: A, S, D, F, H, J, K, L
* 9 Keys: A, S, D, F, Space, H, J, K, L

## How to Use
Open chart editor, go to events and do activate extra keys, type in key amount and place event (you can also add a script that runs the event on create post).

Charting:
Now this is one annoying limitation of using lua for this, you have to use note types to place the extra colors, the note type called extras
will place the other colored directions, and the space note type will place the space note, it doesn't matter which direction you place on, use the charter zoom to place duplicate directions.

Some Notes about how it works:
So with the way extra keys are added, it creates an entirely new set of strums, seperate from the original 4k ones,
you switch between them with the activate/disable extra keys events

This new set of strums are accessed differently, there's no playerstrums or oppenentstrums you have to access with get/setpropertyFromGroup
they are now just lua sprites, the name of the sprites are the numbers 0-17, all strums should be available at all times due to mania changes
the 0-8 are the opponent strums, 9-17 are player strums, note that if you are using 6k or 7k, the in game strums are ordered differently, imagine if
all the strums are 9k at once, but the other strums that are not used for that key amount are hidden, because that's how it works, it still uses the same ordering as 9k, just useful to know if you try to do modchart stuff with arrows.

Another thing to note, goodnotehit function on other scripts will NOT work, because everything had to be rewritten for the input, and I don't think its possible to directly call a function on all scripts (I don't know psych that well maybe you can??????), so any note types you add, you have to add its goodnotehit code into the extra keys script.

On the topic of note types, to get them to work on the extra notes, you have to make a duplicate note type with either "extra" or "space" in the name,
there's not much that can be done about it lol.

There's currently no notesplashes or rating/combo popups when using extra keys, though they could be added in the future (plz make these available through lua ShadowMario)

Also if you're on the latest build from GitHub, copyX is disabled cuz of note directions so idk if notes might sometimes glitch out idk lol.

## One More Thing
Credits go to [TheZoroForce240](https://gamebanana.com/members/1708748) for this script.