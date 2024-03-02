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
- **`planet.generateBases(self)`** categorizes the `planet.starportQuality` into different changes of having a particular kind of base inside of or near the starport, like a `'Naval'` or `'Scout'` base. It will roll 2D6 against each of these base types, like a *difficulty check*. If it succeeds, it will be added to `planet.bases`.
- **`planet.generateLanguage(self)`** contains a ripped list from *Cyberpunk 2020*'s *ethnicity* table, with a few minor tweaks (forgive me, Mike Pondsmith). It will choose a random language picked from a few regions on Earth, like `'Swahili'`, `'Czech'`, and `'Greek'`.
- *Gameplay Note: in 'Starboard, Renegade!', space is dominated by humans. Many planets were initially colonized by a group of people who spoke the same language, and many times over that language, or a derivation of it, becomes the 'native tongue'. True "Alien" life is extremely rare, and would barely constitute 1% of known life in the universe.*

## Printing to the Terminal
**`planet.print(self)`** is the main program used to put `planet` information on the terminal in a readable manner. The function will exclude certain information spaces if they are empty, and otherwise just construct the output of the following four functions:
- **`planet.returnUWP(self)`** returns the `planet.uwp` elements in a single string, in order after being translated to hexadecimal by `hexSwitch()`.
- **`planet.travelCodesFormat(self)`** returns `planet.codes` as a string to be added to the end of the *UWP*.
- **`planet.returnTagline(self)`** will return the `planet.hex`, `planet.name`,  `planet.uwp`, and `planet.codes` if there are any.
- **`planet.assessPPE(self)`** just reads the boolean `planet.ppe` variables and returns an appropriate string if `True`, i.e. `Respirator, Filter`.

When using `planet.print()`, the terminal should read like this:
```
PLANET
0702 Rilo-10 B636566-8 NI 
Good Starport Quality | Berth 1000 Cr.
Refined fuel | Spacecraft Repair Facilities
Diameter: 9600km (0.7gs) | Low Grav. Wrn. (5 weeks acc.)
Very Thin Atmosphere | 58% Liquid Ocean
Temperate Climate | High 30°C | Low 0°C
PPE: Respirator
Captive Government | Progressive | Law 6
pop. 492490 | 51 people per sqkm
Language Base: Lingua Astra
Known Factions:
1. Notable, Liberal
['Naval', 'Scout', 'Research', 'TAS/TT', 'Imperial Consulate']
```
Hopefully, a lot of this information should be relatively easy to guess what it represents. 
> This screen represents the first tool usable in the program's original purpose, to provide inspiration for role-playing locations. For this example, `Rilo-10` seems to be relatively small, 70% the size of Earth, based on the planet's `0.7gs` of gravity, which looks would take 5 weeks to acclimate to. The planet has the `code` `NI`, which stands for non-industrial; the planet cannot support any heavy industry. The atmosphere is thin enough to require a `Respirator` in order to breathe on the surface. It is temperate and half-covered in water. The population density is fine, and the cultures of `Progressive` and `Liberal` for the government and its only other faction show good news for not being much violence in the streets. Because the government is a `Captive Government`, the language is `Lingua Astra` (the *lingua franca* of the stars),, and it seems that every available base is nearby, I would pose that this settlement is almost entirely run by the federal government, whose offices are represented by an `Imperial Consulate`. The law level is even a little more relaxed than on many other worlds, and the technology level is just a little more advanced. I would say this is a comfortable world to live on that mostly deals in administrative or passer-by matters.

***

## Generating a Galaxy
- **`generateHexList(rows,columns)`** will create and return a list of strings that represent spaces on a hex map. The product of `rows` and `columns` represents the total number of hexes that can be created. In a four-digit string, each row is represented in the ones place, while each column is represented in the hundreds place. Therefore, `generateHexList(5,5)` would return a list of hexes ranging from `'0101'` to `'0505'`. Each of these hexes is given a 50% chance of containing a world, and only those hexes which have been approved for world generation will be returned in the list.
```
def generateHexList(rows, columns):         # Creates and returns a list of inhabited planets' hex locations.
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