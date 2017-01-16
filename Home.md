# Introduction

This Shiny app runs from R with RStudio and various libraries installed. There are two stages to using this software. 

1. Identify the corpus of text you want to use. This should ideally be at least hundreds of thousands of words, if not larger. Clean the corpus and regularize it in the way described on the next page. Then run create the wordvectors as shown there. The output will be two files--one with the cleaned corpus text and the other with the vector model of the word associations. These two files are required to run the app.
2. Launch the app and load the text and model. The app allows you to explore the corpus by exploring the model at one point--either a word or algebra done on words via the vector model.

To try out the app without going through step 1, I have created sample files using the Project Gutenberg text of the King James Bible (I stripped out the meta-data first, including passage references). You can download these two files and go to step 2 above. 

* [KJ Bible processed text](https://furman.box.com/s/2kptjtzjp91dhr1od82z0bthsuk210jx)
* [KJ Bible word vectors](https://furman.box.com/s/n25psod2d2krxgtvqrmrw1gikjkvftaz)

For illustration purposes, there is one modification to the text, viz, I replaced the word "love" in the old testament with "loveot" and in the new testament with "lovent" so that you can try out some algebra (try entering "lovent-loveot").

## Installation
All of the software is freely obtainable.

1. Install R -- [here's the windows page](https://cran.r-project.org/bin/windows/base/)
2. Install [RStudio](https://www.rstudio.com/products/rstudio/download/)
3. Install Rtools -- [see this page for windows](https://github.com/stan-dev/rstan/wiki/Install-Rtools-for-Windows)
4. Install the libraries you need by running these commands at the R command prompt in RStudio
5. install.packages("devtools") # allows installing packages from github
6. library(devtools) # turn on the library
7. install_github("bmschmidt/wordVectors") # install the wordVectors library
8. install.packages(c("shiny","dplyr","tidy","igraph","ggvis","stringr","tsne","tm","readr"))

If you haven't used R before, you may run into a snag somewhere along the way. Finding a local expert can ease the pain. I have had heartburn getting Rtools hooked up correctly. It may take a bit to download and install all the packages and their dependencies. The console window at the bottom of Rstudio will tell you if you have errors, and you may have to run it more than once if there's a dependency problem (i.e. a package that is a prerequisite to the one you're loading--it will be installed first, but sometimes things go awry). 

Download the applications files ui.R and server.R and put them in a folder like "wordTree" or something. 

## Launching the application

Run RStudio to get started, and use the file menu to open either ui.R or server.R (it doesn't matter which) from the folder you created. Use the "run" button near the top middle to launch the application. 

![](http://i.imgur.com/u44tyj4.png)

## Background
I highly recommend reading [Ben Schmidt's blog](http://bookworm.benschmidt.org/posts/2015-10-25-Word-Embeddings.html) post on the use of word embeddings (vectors) in digital humanities. The heavy lifting is done by his package wordVectors, which implements the word2vec algorithm released by Google a couple of years ago. 

For a more technical explanation of what's going on, see ["Word2Vec Parameter Training Explained"](http://www-personal.umich.edu/~ronxin/pdf/w2vexp.pdf) by Xin Rong. 

For a comparison to matrix-factorization methods (e.g. LSA) see [Neural Word Embedding
as Implicit Matrix Factorization](https://papers.nips.cc/paper/5477-neural-word-embedding-as-implicit-matrix-factorization.pdf) by Levy and Goldberg. The latter also has some accessible slides on the topic here.

Other references:
* [The Role of Context Types and Dimensionality in Learning Word Embeddings](https://arxiv.org/pdf/1601.00893.pdf)
* [TensorFlow](https://www.tensorflow.org/tutorials/word2vec/)
* [word2vec Explained: Deriving Mikolov et al.’s
Negative-Sampling Word-Embedding Method](https://arxiv.org/pdf/1402.3722v1.pdf)
* [Predicting Student Grade Based on Free-Style Comments Using Word2Vec and ANN by Considering Prediction Results Obtained in Consecutive Lessons](https://eric.ed.gov/?id=ED560772) (NB. Paywall)
* [Distributed Representations of Sentences and Documents](https://cs.stanford.edu/~quocle/paragraph_vector.pdf)
* [Skip-thought Vectors](http://papers.nips.cc/paper/5950-skip-thought-vectors.pdf)


