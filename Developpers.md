Here will be a bigger section in which all of luna's inner workings will be detailed.

# Chat Formatting

Luna's API includes functions for formatting text with color or formatting data such as numbers, vectors, angles and even entities.
All this formatting is perfomed by the mfchat.parseMessage() function.

The parseMessage will also treat formatting codes nested into each others.
A nested formatting code will be treated before the parent formatting code, however, the parent will be treated before going to the next parent formatting code. 

Let's say we have this string to tread :
aa


All currently existing formatting codes are listed here : 