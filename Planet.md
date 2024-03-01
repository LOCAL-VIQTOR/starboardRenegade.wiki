## Generating a Planet
`planet.generate(self,hexField,printX)` is the main function for putting a planet together. `hexField` can be inspected under *Generating a Galaxy*, while `printX` is a boolean variable that will print out the planet details at the time of generation if `True`. Most likely, you will only want to print these details later than at their inception. I've modeled the structure of the wiki to follow the flow of this function.
```
    def generate(self, hexField, printX):
        self.generateHex(hexField)
        self.generateName()
        self.generateStarport(d(2,6,-2))
        self.generateSize(d(2,6,-2))
        self.generateAtmosphere(d(2,6,-7) + self.uwp[1])
        self.generateClimate()
        self.generateHydrographics()
        self.generatePopulation()
        self.generateGovernmentAndCulture()
        self.generateFactions()
        self.generateLawLevel()
        self.generateTechLevel()
        self.generateTravelCodes()
        self.generateBases()
        self.generateLanguage()
        if printX == True:
            self.print()
            print()
```
### Identification Details
- **`planet.generateHex(self,hexField)`** takes the first hex string in the `hexField` list, sets it as `planet.hex`, and then removes it from the list so another planet can take the next one in line.
- **`planet.generateName(self)`** has two lists that contain the beginning and end of the NATO phonetic alphabet, respectively. It will return a random combination of two of these (and a few other additions), followed by a number that represents its distance from that system's star, or other center of orbit.
- **`planet.generateStarport(self,result)`** will take the `result` (in this random generation, 2D6-2) and separates them into grades of `'A'` through `'E'`, with `'X'` representing no starport at this location. This roll sets the first place of `planet.uwp`, `planet.starportQuality`, `planet.berthingCost` (the cost of landing at the starport), `planet.fuel` (the type of fuel available), and `planet.facilities` (the kind of sjip the repair facilities can handle).

### Geographical Details
- **`planet.generateSize(self,sizeResult)`** will take `sizeResult` (again, a 2D6-2) and set it as `planet.uwp[1]`, determine `planet.size` in kilometers, and set an appropriate `planet.surfaceGravity`, which is listed as a percentage of Earth's gravity (%gs). If there is no noticable gravity, `planet.negligibleGravity` will be set to `True`. Planets with a `surfaceGravity` less than `0.75` will have `planet.lowGravity` set to `True`, and likewise over `1.25` will have `planet.highGravity`. Both of these indicate an acclimation period of 1D6 weeks until the players are accustomed. 
- **`planet.genrateAtmosphere(self,atmosphereResult)`** takes the `atmosphereResult` roll of 2D6-7+`planet.uwp[1]` (the `planet.size`), restricts the number to between `0` and `15` to represent the 16 styles of atmosphere, and sets that as `planet.uwp[2]`. From there, it sets `planet.atmosphere` and its associated values based on that result, along with `planet.taintedAtmosphere` if it is applicable. It will also set the *Personal Protective Equipment (PPE)*, which determines which equipment would be needed to walk on the surface: `planet.vaccSuit`, `planet.respirator`, `planet.filter`, `planet.airSupply`, and `planet.ppeVaries`.
- **`planet.generateClimate(self)`** determines the average climate based on the atmospheric level, `planet.uwp[2]` and a roll of 2D6. The result of which will set `planet.climate` as a list: `[tempLow,tempHigh,'Climate Type']`, the temperatures listed in Celsius. If `planet.uwp[2]` is `1` or `2`, it will also flag `planet.temperatureSwings`, which indicates that that temperature will swing wildly following the planet's circadian rhythm, from freezing cold to roasting hot. A planet can be `'Frozen'`, `'Cold'`, `'Temperate'`, `'Hot'`, or `'Roasting'`. It is not reflected in `planet.uwp`.
- **`planet.generateHydrographics(self)`** sets `planet.uwp[3]` based off a 2D6 roll with a modifier based on `planet.uwp[2]` (atmosphere) and `planet.climate`. From `planet.uwp[3]`, `planet.hydrosphere` is set and represents the percent of the planet's landmass that is covered in water. `earth.hydrosphere` would be `0.71`.

### Socioeconomic Details
- **`planet.generatePopulation`** will set `planet.uwp[4]` with a 2D6-2 roll and will represent 10^`uwp[4]` members of the population, using `math.pow()`. It will then set `planet.population` to a random integer between the original `math.pow()` equation and 10x that amount for the exact population of the planet. Dividing the population by the `planet.size` will give you the average number of members per square kilometer, `planet.populationDensity`. 
- *Gameplay Note: For humans, a "people crush" at rowdy and overcrowded events starts to become a danger at around 5 people per meter. For this purpose, a `planet.populationDensity` of 5,000 represents `1 SCI`, which stands for Sophont Crush Index. Anything exceeding `0.8 SCI` will have to take careful infrastructure endeavors to provide people places to live without extreme, daily riots.* 
- **`planet.governmentTypes(self,roll)`** and **`planet.cultureTypes(self,roll)`** are both lists of governments and cultures respectively that will return an instance, like `'Representative Democracy'` for a government or `'Deceptive'` for a cultural trait. `planet.culture` is not represented in `planet.uwp`. They are used in the next function:
- **`planet.generateGovernmentAndCulture`** sets `planet.uwp[5]` to 2D6-7+`planet.uwp[4]`. If the government is `'Balkanization'`, then `planet.balkanization = True`. It will then set the `planet.government` tag with `planet.governmentTypes(self.uwp[5])` and the `planet.culture` tag with a result from `planet.cultureTypes(dsixtysix(0,0))`.
- **`planet.generateFactions(self)`** will roll 1D3 factions to be present on the planet other than the starport or the planet's main government. It will have a modifier of `+1` if there is `'No Ruling Government'` or it is experiencing `'Balkanization'`, and `-1` if it is ruled by a `'Charismatic Dictator'`. Each faction is assigned a `factionStrength`, representing how powerful it is compared to the government, and have its own culture assigned by `planet.cultureTypes(dsixtysix(0,0))`. They are then all placed in `planet.factions`. They are not represented in `planet.uwp`.
- **`planet.generateLawLevel(self)`** represents how much on the planet may be considered illegal. It is represented by `planet.uwp[6]` and is a flat roll of 2D6-7+`planet.upw[5]` (`planet.government`).
- **`planet.generateTechLevel(self)`** rolls 1D6 and takes all the qualities dedicated in `planet.uwp` as modifiers to that roll, including a "Minimum TL" that must be met in order to survive certain atmospheric conditions. The higher the TL, the more advanced the technology available to the people living there, outside of the starport. 
- **`planet.generateTravelCodes(self)`** takes the details available in `planet.uwp` and attempts to categorize it with 'Travel' `planet.codes`. These help to determine the amount of freight and the supply or demand of that freight on the planet for various sellers and buyers. Examples include agricultural `Ag`, high-population `Hi`, and rich `Ri`.

***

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