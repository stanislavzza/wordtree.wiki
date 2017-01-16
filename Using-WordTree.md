## Rationale
Texts are high-dimensional objects, which we normally scan linearly (reading), making it difficult to distill generalities; it's only with great effort that concordances and indices are produced by hand. Many kinds of text processing reduce the dimensionality in one way or another, to report back some aspect or other of a text or corpus. This inevitably gives up something, and the method used determines that--an ngram approach has a fixed scope of context, for example. The method of word representations in a geometrical space trained by an artificial neural net are no different--we get only a kind of contextual information about a particular word (or, as we shall see, arithmetic calculations on words).

The intent of this app is to allow interactive visual inspection of this context. The interactivity is via choosing the word to inspect, and then creating a dynamic representation of the "neighborhood" induced by the cosine distance to other words. For example, here is a static version of the the neighborhood of "tree" in the sample data provided (the KJ Bible).

![](http://i.imgur.com/iCkyld9.png)

_Figure 1. Word Tree showing the neighborhood of "tree." The sliders allow for adjusting the threshold for nearness and the number of words shown._


## Loading Data

After the application is launched, use the two file upload interfaces to supply the text and the model. Note that these have to be created prior to running wordTree. This is usually a time-consuming operation, involving cleaning up the text corpus and numerically calculating the model. A large corpus can take a long time to model (minutes, hours, weeks, depending on the size and your computing power). To see how to do that, please refer to the "creating models" page of this wiki.

## Word Frequencies

After loading the required files, you'll see the interface change to a word frequency explorer. You can use the search bar to look for a particular word, or sort by frequency by clicking the arrows at the top.

![](http://i.imgur.com/Xkxsxsb.png)

_Figure 2. The frequency browser, which appears after loading the data._

You can use the tab at the top to come back to the frequency browser later if you like.

## Word Neighbors

Entering a word in the left search bar "Which word to inspect?" will find the closest neighbors to that word, using [cosine distance](https://en.wikipedia.org/wiki/Cosine_similarity). Smaller distances mean that in the model, the words are in some sense closer. As a heuristic we can think of it as a kind of semantic distance, so that synonyms end up close to one another, plurals end up close to the singulars of nouns, and so on.

![](http://i.imgur.com/dN1iuya.png)

_Figure 3. The target term "tree" is close to "fig" because they are so often used together._

## Quotes

The Quotes tab shows randomly selected texts that have the target word in the middle. Usually, punctuation will be removed, and other regularizations imposed (e.g. all lower case). 

![](http://i.imgur.com/J9OFSFb.png)

_Figure 4. Randomly selected quotes that contain "tree"_

## Trees (Networks)

To get a better sense of how the word neighbors of a search term relate to one another, use the Network tab. The interface is not completely intuitive here. The sequence is:

1. Enter the search term and click "Go." 
2. Choose the number of words you want to see on the left slider and click "Generate Network." 
3. Use the right slider to dynamically change the tree by increasing or decreasing the threshold of connectivity, which is how close words have to be (in cosine distance) to be connected. The interface here uses similarity = 1 - distance, for no good reason. In other words, higher = closer on this screen. 

See Figure 1 above for an example. You can use the mouse to roll over a word to find its frequency. Note that, like a subway map, the distances of the line connectors carry no meaning--it's only the connectivity that matters. The arrangement on the screen is decided by presentation values (an algorithm attempts to make an orderly display), not to carry any meaning about the distances between words. As the right hand slider is moved to the left, the threshold for similarity is increased (i.e. distance threshold is decreased), and you'll see fewer connections--only the ones that meet that criterion. 

## Vector Arithmetic

In addition to entering a word from the text, you can do simple operations on the words. This is done by vector arithmetic. With a large enough and homogeneous enough corpus, this allows analogy-like associations to be calculated, like **King - Man + Woman** gets us close to **Queen**.

Valid operations:
* Addition, word1 + word2 + etc
* Subtraction, word1 - word2 - etc
* Averaging, word1 & word2 & etc
* Averaging by prefix, prefix_, for example to average all the words starting with "strong" use "strong_"

These can be used in combination, but note that there is no grouping operator (e.g. no parentheses). 
