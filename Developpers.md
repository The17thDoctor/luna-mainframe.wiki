Here will be a bigger section in which all of luna's inner workings will be detailed.

# Chat Formatting

Luna's API includes functions for formatting text with color or formatting data such as numbers, vectors, angles and even entities.
All this formatting is perfomed by the mfchat.parseMessage() function.

The function takes as argument the message to format then the potential variables to integrate into the text. The order of the variables given must match the order of the formatting codes given.

The parseMessage will also treat formatting codes nested into each others.
A nested formatting code will be treated before the parent formatting code, however, the parent will be treated before going to the next parent formatting code. 

Let's say we have this string to treat : 
>{d {s}} {v}

The operating order will be s -> d -> v where an entire block will be recursively treated before going to the next, this means that the function will expect first a string variable, then a number and finally a vector, not a number, string, and vector.

All currently existing formatting codes are listed here with examples on their function : 

### The number formatting code {d <n> <f>} : 
This formatting code takes in any number and outputs a formatted number.
<n> Is the rounding parameter, the formatting function will keep n decimals.
<f> Is the format parameter, it tells how the number should be formatted specifically.

#### Examples :
| Formatting Code | Input Data | Output Text           | Comment                                      |
|-----------------|------------|-----------------------|----------------------------------------------|
| {d}             | 5.67212    | 5.67212               |                                              |
| {d 2}           | 5.67512    | 5.68                  |                                              |
| {d 02}          | 5          | 5.00                  | Adds trailing zeros                          |
| {d s}           | 1000000    | 1 000 000             | Splits the number for a more readable output |
| {d s}           | 1525.15    | 1 525.15              |                                              |
| {d p}           | 0.51152    | 51.152%               | Converts to percents                         |
| {d 2 p}         | 0.51152    | 51.15%                |                                              |
| {d 02 p}        | 0.51       | 51.00%                |                                              |
| {d t}           | 3031       | 50m31s                | Converts to short time notation              |
| {d T}           | 3031       | 50 minutes 31 seconds | Converts to long time notation               |
| {d -1 t}        | 3031       | 50m30s                | Rounds up                                    |