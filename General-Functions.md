## Dice Rolling Functions
**`d()`**: The basic dice rolling function of the program. `dice` represents the number of dice to be rolled, `base` represents the die's denomination (D6, D10, D20, etc.), and `mod` is the modifier to the roll. 2D6+1 would be `d(2,6,1)`.
```
def d(dice,base,mod):
    result = mod
    for i in range(dice):
        result += random.randint(1,base)
    return result
```
**`dsixtysix()`**: A specialty dice roller function representing 'D66', rolling 2D6 and using them as representations of the tens and ones place. `tens_modifier` and `ones_modifier` change the result in expected ways.
```
def dsixtysix(tens_modifier, ones_modifier):
    return (random.randint(1, 6) * 10) + random.randint(1, 6) + (tens_modifier * 10) + ones_modifier
```