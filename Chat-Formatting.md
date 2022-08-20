Luna's libraries include functions for formatting text with color or formatting data such as numbers, vectors, angles and even entities.
All this formatting is perfomed by the mfchat.parseMessage() function.

The function takes as argument the message to format then the potential variables to integrate into the text. The order of the variables given must match the order of the formatting codes given.

The parseMessage will also treat formatting codes nested into each others.
A nested formatting code will be treated before the parent formatting code, however, the parent will be treated before going to the next parent formatting code. 

Let's say we have this string to treat : 
>{d {s}} {v}

The operating order will be s -> d -> v where an entire block will be recursively treated before going to the next, this means that the function will expect first a string variable, then a number and finally a vector, not a number, string, and vector.

All currently existing formatting codes are listed here with examples on their function : 

***

### Numbers {d \<r> \<f>}
This formatting code takes in any number and outputs a formatted number.<br />
\<r> is the rounding parameter, the formatting function will keep r decimals.<br />
\<f> is the format parameter, it tells how the number should be formatted specifically.

**Examples :**
| Formatting Code | Input Data | Output Text           | Comment                                      |
|-----------------|------------|-----------------------|----------------------------------------------|
| {d}             | 5.67212    | 5.67212               |                                              |
| {d 2}           | 5.67512    | 5.68                  |                                              |
| {d 02}          | 5          | 5.00                  | Adds trailing zeros                          |
| {ds}            | 1000000    | 1 000 000             | Splits the number for a more readable output |
| {ds}            | 1525.15    | 1 525.15              |                                              |
| {dp}            | 0.51152    | 51.152%               | Converts to percents                         |
| {dp 2}          | 0.51152    | 51.15%                |                                              |
| {dp 02}         | 0.51       | 51.00%                |                                              |
| {dt}            | 3031       | 50m31s                | Converts to short time notation              |
| {dT}            | 3031       | 50 minutes 31 seconds | Converts to long time notation               |
| {dt -1}         | 3031       | 50m30s                | Rounds up                                    |


### Strings {s \<c>}
Takes in any string and outputs that same string.<br />
\<c> is the color parameter, if provided it will turn that whole string into the given color.

**Examples :**
| Formatting Code       | Input Data        | Output Text       | Comment                                             |
|-----------------------|-------------------|-------------------|-----------------------------------------------------|
| {s}                   | My awesome Text ! | My awesome Text ! |                                                     |
| {s red}               | My awesome Text ! | My awesome Text ! | Every colors described above are valid              |
| {s color}             | My awesome Text ! | My awesome Text ! | Takes in a color as argument                        |
| {s color 100 255 100} | My awesome Text ! | My awesome Text ! | The color is directly input in the string to format |


### Angles {a \<r>}
Takes in any angle and outputs a color coded angle.<br />
\<r> is the rounding parameter, similar to {d}'s rounding.

**Examples :**
| Formatting Code | Input Data                | Output Text                |
|-----------------|---------------------------|----------------------------|
| {a}             | Angle(3.5892, 5.325, 1.2) | Angle(3.5892, 5.325, 1.2)  |
| {a 3}           | Angle(3.5892, 5.325, 1.2) | Angle(3.598, 5.325, 1.2)   |
| {a 03}          | Angle(3.5982, 5.325, 1.2) | Angle(3.598, 5.325, 1.200) |


### Vectors {v \<r>}
Takes in any vector and outputs a color coded vector.<br />
\<r> is the rounding parameter, similar to {d}'s rounding.

**Examples :**
| Formatting Code | Input Data                 | Output Text                 |
|-----------------|----------------------------|-----------------------------|
| {v}             | Vector(3.5892, 5.325, 1.2) | Vector(3.5892, 5.325, 1.2)  |
| {v 3}           | Vector(3.5892, 5.325, 1.2) | Vector(3.598, 5.325, 1.2)   |
| {v 03}          | Vector(3.5982, 5.325, 1.2) | Vector(3.598, 5.325, 1.200) |


### Colors {color}
Takes in either colornames or an RGB code or a color from the arguments and sets the next text to display in that color.<br />
Currently available color codes are : **red, blue, green, orange, yellow, purple, gray, white, black, darkgray, darkred, prefix**

**Examples :**
| Formatting Code     | Input Data | Output Text | Comment                                            |
|---------------------|------------|-------------|----------------------------------------------------|
| {red}               | Any Text   | Any Text    | Same text but in red                               |
| {color}             | Any Text   | Any Text    | Takes the color from the function arguments        |
| {color 100 200 100} | Any Text   | Any Text    | Takes the color directly from the string to format |

### Entities {e} ; {E} ; {en}
Takes in any entity and outputs a string representing that entity.

**Examples :**
| Formatting Code | Input Data | Output Text | Comment                                                                            |
|-----------------|------------|-------------|------------------------------------------------------------------------------------|
| {e}             | Any Entity | [ID] class  |                                                                                    |
| {E}             | Any Entity | class       |                                                                                    |
| {en}            | Any Entity | Pretty Name | Not all entities have a pretty name set, if none is found, class name will be used |

### Players {p} ; {P}
Takes in any player and outputs their playername

**Examples :**
| Formatting Code | Input Data        | Output Text       | Comment                                            |
|-----------------|-------------------|-------------------|----------------------------------------------------|
| {p}             | Any Player Entity | The Player's Name | Remains the color of the text before it            |
| {P}             | Any Player Entity | The Player's Name | The name is color coded to the person's rank color |
| {P Some Text}   | Any Player Entity | Some Text         | The text is color coded to the person's rank color |