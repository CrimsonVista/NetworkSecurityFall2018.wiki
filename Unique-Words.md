# Requirements

Given a large string representing a text file, which could contain multiple sentences, return the unique words and how often each word appears in the text file. Words will be space delimited, meaning `any one` will count as two separate words, but `anyone` should count as one word. Remember that when counting words, we are ignoring punctuation and cases, so `hello!` and `HELLO` are the same word.

# Example

Given:

`This is a sentence with some repeated words and some non-repeated words.`

We expect:

| Word | Count |
| ---- | ----- |
| this | 1 |
| is | 1 |
| a | 1 |
| sentence | 1 |
| with | 1 |
| some | 2
| repeated | 1 |
| words | 2
| and | 1 |
| non-repeated | 1 |

