## Dice Rolling Functions
### *`d(dice,base,mod)`*
The basic dice rolling function of the program. `dice` represents the number of dice to be rolled, `base` represents the die's denomination (D6, D10, D20, etc.), and `mod` is the modifier to the roll. 2D6+1 would be `d(2,6,1)`.
```
def d(dice,base,mod):
    result = mod
    for i in range(dice):
        result += random.randint(1,base)
    return result
```
### *`dsixtysix(tens_modifier,ones_modifier)`*
A specialty dice roller function representing 'D66', rolling 2D6 and using them as representations of the tens and ones place. `tens_modifier` and `ones_modifier` change the result in expected ways. `return (random.randint(1, 6) * 10) + random.randint(1, 6) + (tens_modifier * 10) + ones_modifier`
## Alphanumeric Functions
### *`hexSwitch(number)`*
Translates a `number` into a hexadecimal `string`.
```
def hexSwitch(number):  
    if number < 10: return str(number)
    if number == 10: return 'A'
    if number == 11: return 'B'
    if number == 12: return 'C'
    if number == 13: return 'D'
    if number == 14: return 'E'
    if number == 15: return 'F'
    if number == 16: return 'G'
    if number == 17: return 'H'
    if number == 18: return 'J'
    if number == 19: return 'K'
    if number == 20: return 'L'
```
### *`alphaSwitch(numLet)`*
Translates `numLet` from either an `integer` to its respective letter `string` or vice versa.
```
def alphaSwitch(numLet):  # Takes either a number or a
    if str(numLet).isdigit() == True:  # letter and returns the inverse
        if numLet == 1: return 'A'
        if numLet == 2: return 'B'
        if numLet == 3: return 'C'
        if numLet == 4: return 'D'
        if numLet == 5: return 'E'
        if numLet == 6: return 'F'
        if numLet == 7: return 'G'
        if numLet == 8: return 'H'
        if numLet == 9: return 'I'
        if numLet == 10: return 'J'
        if numLet == 11: return 'K'
        if numLet == 12: return 'L'
        if numLet == 13: return 'M'
        if numLet == 14: return 'N'
        if numLet == 15: return 'O'
        if numLet == 16: return 'P'
        if numLet == 17: return 'Q'
        if numLet == 18: return 'R'
        if numLet == 19: return 'S'
        if numLet == 20: return 'T'
        if numLet == 21: return 'U'
        if numLet == 22: return 'V'
        if numLet == 23: return 'W'
        if numLet == 24: return 'X'
        if numLet == 25: return 'Y'
        if numLet == 26: return 'Z'
    if str(numLet).isdigit() == False:
        if numLet == 'A': return 1
        if numLet == 'B': return 2
        if numLet == 'C': return 3
        if numLet == 'D': return 4
        if numLet == 'E': return 5
        if numLet == 'F': return 6
        if numLet == 'G': return 7
        if numLet == 'H': return 8
        if numLet == 'I': return 9
        if numLet == 'J': return 10
        if numLet == 'K': return 11
        if numLet == 'L': return 12
        if numLet == 'M': return 13
        if numLet == 'N': return 14
        if numLet == 'O': return 15
        if numLet == 'P': return 16
        if numLet == 'Q': return 17
        if numLet == 'R': return 18
        if numLet == 'S': return 19
        if numLet == 'T': return 20
        if numLet == 'U': return 21
        if numLet == 'V': return 22
        if numLet == 'W': return 23
        if numLet == 'X': return 24
        if numLet == 'Y': return 25
        if numLet == 'Z': return 26
```