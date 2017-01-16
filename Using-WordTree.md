## Rationale
Texts are high-dimensional objects, which we normally scan linearly (reading), making it difficult to distill generalities; it's only with great effort that concordances and indices are produced by hand. Many kinds of text processing reduce the dimensionality in one way or another, to report back some aspect or other of a text or corpus. This inevitably gives up something, and the method used determines that--an ngram approach has a fixed scope of context, for example. The method of word representations in a geometrical space trained by an artificial neural net are no different--we get only a kind of contextual information about a particular word (or, as we shall see, arithmetic calculations on words).

The intent of this app is to allow interactive visual inspection of this context. The interactivity is via choosing the word to inspect, and then creating a dynamic representation of the "neighborhood" induced by the cosine distance to other words. For example, here is a static version of the the neighborhood of "tree" in the sample data provided (the KJ Bible).

![](http://i.imgur.com/iCkyld9.png)
_Figure 1. Word Tree showing the neighborhood of "tree." The sliders allow for adjusting the threshold for nearness and the number of words shown._

 

## Loading Data

After the application is launched, use the two file upload interfaces to supply the text and the model. 

## Vector Arithmetic

In addition to entering a word from the text, you can do simple operations on the words. This is done by vector arithmetic. With a large enough and homogeneous enough corpus, this allows analogy-like associations to be calculated, like **King - Man + Woman** gets us close to **Queen**.

Valid operations:
* Addition, word1 + word2 + etc
* Subtraction, word1 - word2 - etc
* Averaging, word1 & word2 & etc
* Averaging by prefix, prefix_, for example to average all the words starting with "strong" use "strong_"

These can be used in combination, but note that there is no grouping operator (e.g. no parentheses). 
