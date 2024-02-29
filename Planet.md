## Generating a Planet
`planet.generate(self,hexField,printX)` is the main function for putting a planet together. `hexField` can be inspected under *Generating a Galaxy*, while `printX` is a boolean variable that will print out the planet details at the time of generation if `True`. Most likely, you will only want to print these details later than at their inception. I've modeled the structure of the wiki to follow the flow of this function.
```
    def generate(self, hexField, printX):
        self.generateHex(hexField)
        self.generateName()
        self.generateStarport(d(2,6,0))
        self.generateSize(d(2,6,-2)) # generateAtmosphere
        self.generateAtmosphere(d(2,6,-7) + self.uwp[1])
        self.generate_climate()
        self.generate_hydrographics()
        self.generate_population()
        self.generate_government_and_culture()
        self.generate_factions()
        self.generate_law_level()
        self.generate_tech_level()
        self.generate_travel_codes()
        self.generate_bases()
        self.generate_language()
        if printX == True:
            self.print()
            print()
```
- **`planet.generateHex(self,hexField)`** takes the first hex string in the `hexField` list, sets it as `planet.hex`, and then removes it from the list so another planet can take the next one in line.
- **`planet.generateName()`** has two lists that contain the beginning and end of the NATO phonetic alphabet, respectively. It will return a random combination of two of these (and a few other additions), followed by a number that represents its distance from that system's star, or other center of orbit.

## Generating a Galaxy
- **`generateHexList(rows,columns)`** will create and return a list of strings that represent spaces on a hex map. The product of `rows` and `columns` represents the total number of hexes that can be created. In a four-digit string, each row is represented in the ones place, while each column is represented in the hundreds place. Therefore, `generateHexList(5,5)` would return a list of hexes ranging from `'0101'` to `'0505'`. Each of these hexes is given a 50% chance of containing a world, and only those hexes which have been approved for world generation will be returned in the list.
```
def generateHexList(rows, columns):         # Creates and returns a list of habited planets' hex locations.
    hexes = []                              # Creates an empty list waiting for hexes
    for x in range(columns):                # Creates a hex where the x location (x*100+y) up to 9999.
        for y in range(rows):
            z = (x + 1) * 100 + y + 1
            if x < 10:                      # Add a leading 0 if hex is less than 1000
                z = '0' + str(z)
            if x >= 10:
                z = str(z)
            c = random.randint(1, 2)        # Gives each hex a 50/50 shot of containing a settled world.
            if c == 2: hexes.append(z)      # Adds successful hexes to the hexes list
    return hexes
```
- **`spawnPlanet(hexField,printX)`** initializes a default world (in this project, a world's placeholder name is `hallowsbelt`) as a `planet()` class, creates the world with the `planet.generate()` function, which contains `generate_hex(hexField)`, which takes the next available hex in the `hexField` list, and then removes it to make way for the next planet. This function then returns the planet's data with the assigned hex.
```
def spawnPlanet(hexField, printX):
    hallowsbelt = planet()
    hallowsbelt.generate(hexField, printX)
    return hallowsbelt
```
- **`generateGalaxy(rows,columns)`** generates and returns a `galaxy`, a list of generated planets. Combines `generateHexList()` and `spawnPlanet()` for the final product.
```
def generateGalaxy(rows, columns):
    hexField = generateHexList(rows, columns)
    galaxy = []
    for l in range(len(hexField)):
        hallowsbelt = spawnPlanet(hexField, False)
        galaxy.append(hallowsbelt)
    return galaxy
```