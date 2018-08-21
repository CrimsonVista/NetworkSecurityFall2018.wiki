# Requirements

You will write a program that converts text to Pig Latin. If you are not familiar with Pig Latin, read up [here](https://en.wikipedia.org/wiki/Pig_Latin). As you can see from the Wikipedia article, to convert a word to Pig Latin you remove the first syllable, unless the word starts with a vowel (“a”, “e”, “i”, “o” or “u”; for our purposes here, “y” is not a vowel). Then put this first syllable at the end of the word and add the suffix “ay”. For example the first syllable of the word “stop” is “st” the rest of the word is “op”, so put the first syllable at the end and you get “op-st” then add “ay” to get “op-st-ay” and you have the pig latin translation of “stop” is “opstay”.

For our purposes we will define the first syllable as all leading consonants. If there are no initial consonants, then there is nothing to move to the end, but you still add “ay”, and in this way “is” which becomes “isay”.

# Example

`i wrote this program because i can not speak pig latin`

becomes

`iay otewray isthay ogrampray ecuasebay iay ancay otnay eakspay igpay atinlay`