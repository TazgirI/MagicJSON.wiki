To build a [[Statement]], every Statement is Tokenised before being fed into the TokensToHolder to make the Statement object.

Each .txt file is processed letter by letter through the Loop

### Loop

EndChar and SoloChar, are Registers (lists) that are filled with specific letters by MagicJSON and any supplementary mods that are used to check a specific letters purposes

CurrentToken is a string (list of letters) that is made from sequential letters being added to it

- If the current letter is an EndChar, CurrentToken is added the list of tokens and set to an empty string
- If the current letter is a SoloChar, the current letter is immediately added to the list of tokens as a string of just itself<sup>*1</sup>. Tokenisation then skips to the next letter
- If the CurrentToken is '"' then it will add '"' to the current token then cycle through the upcoming letters adding them to the current token until a second '"' is hit or the end of the Statement is reached. The current token is then added to the list of tokens. i.e "text inside quotation marks" will be added to the list of tokens as it's whole self, quotation marks include. Tokenisation then skips to the next letter after the second '"'
- If this last step is reached then the current letter is added to the current token and it skips to the next letter


### Examples

concat(+(12 13) "text and more text") would be turned into the following list with the default MagicJSON Registers:

[ concat , ( , + , ( , 12 , 13 , ) , "text and more text" , ) ] 

lessthan(and(add(12d 13.65f) 13) or(22 11)) would be turned into the following list with the default MagicJSON Registers:

[ lessthan , ( , and , ( , add , ( , 12d , 13.65f , ) , 13 , ) , or , ( , 22 , 11 , ) , ) ]







## Advanced Notes

1) If a SoloChar is not also an EndChar then the SoloChar will be passed into List<String> tokens before the String stored in CurrentToken i.e. if '@' was a SoloChar but not an EndChar then "bob@gmail" would turn into [@, bobgmail]. For this reason registering a SoloChar that is not an EndChar is unlikely to be wise as people will find what they're trying to write being improperly parsed.
