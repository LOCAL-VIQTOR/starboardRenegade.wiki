## Imports
- `import random` is used for the basis of all `generate()` functions and dice rollers
- `import math` is used for `math.pow()` in `planet.generate_population()`
- `from time import sleep` is used for dramatically loading elements to the terminal

## Basic Functions
- **`d(dice,base,mod)`** is the basic dice rolling function of the program. `dice` represents the number of dice to be rolled, `base` represents the die's denomination (D6, D10, D20, etc.), and `mod` is the modifier to the roll. 2D6+1 would be `d(2,6,1)`.
```
def d(dice,base,mod):   
    result = mod
    for i in range(dice):
        result += random.randint(1,base)
    return result
```

- **`dsixtysix(tens_modifier,ones_modifier)`** is a specialty dice roller function representing 'D66', rolling 2D6 and using them as representations of the tens and ones place. You can influence the outcome with multiples of 10 or 1 with `tens_modifier` and `ones_modifier`. Used in a select number of *Mongoose Traveller* rolls.

- **`hexSwitch(number)`** translates an integer into a hexadecimal string. Used mostly in translating planet *UWPs* and *Vessel Codes*, it will return the number as a string unless it is in the double digits, in which case it will return `'A'` for `10` and `'B'` for `11`, all the way up to `'L'` for `20`.

- **`alphaSwitch(numLet)`** translates `numLet` from either an integer to its respective letter string, or vice versa. `1` will return `'A'` and `'Z'` will return `26`. Used mostly in *Vessel Drive Performances*.

- **`generateName()`** will generate and return the name of a random character. The first names are mostly traditional English/American first names, and the last names are a list of relatively applicable nouns. A middle initial will also be randomly added. This is an homage to "Toast of London". It is currently untied to a character generator so that it could be used in both the Traveller and Cyberpunk character generators.