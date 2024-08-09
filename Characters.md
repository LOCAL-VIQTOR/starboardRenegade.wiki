# Character Generation
The character generator, handled mostly by `SRcharacters`, receives some data from `SRtools`, takes 'homeworld' data from `SRplanets`, receives a `skills` class from `SRskills`, and then builds the character based on 3 different scripts:
- `SRbackstory` handles the character's childhood and familial status
- `SRoccupation` handles the character's "sebatical", a time where the character has reached an age of self-actualization (16 y/o) but has not yet started their "career".
- `SRlifepath` handles the character's "career", which starts when the character finally travels from their homeworld into the greater galactic stew.

### Generator Function
This can be viewed most clearly in `SRcharacters`:
1. Using `SRplanets`, a homeworld is generated for the character.
2. The character has its class set and then the `character.generate(homeworld)` function is invoked.
3. A name is generated for the character from `SRtools`.
4. Ability scores are rolled.
5. The `character.homeworld` is set.