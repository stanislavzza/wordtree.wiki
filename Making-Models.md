## Cleaning the Corpus

There is no one way to clean up the text you're using, but here's some sample code that was used to prepare student peer review comments for analysis.

    library(dplyr)
    library(tidyr)
    library(stringr)
    library(tsne)
    library(tm)
    library(readr)

    setwd("corpusFolder")
    # combine the individual files into a single one
    file_list <- list.files()
    corpus <- ""
    for(f in file_list){
      corpus <- paste(corpus, read_file(f), collapse = " ")
      print(f)
    }

    # substitute your own clean-up code here
    corpus<- str_replace_all(corpus,"[^[:graph:]]", " ")  # get rid of bad chars
    corpus <- gsub("[^[:alnum:] ]", " ", corpus)
    corpus<- tolower(corpus)
    corpus = str_replace_all(corpus, "\\n", " ")
    corpus = str_replace_all(corpus, "\\r", " ")
    corpus = str_replace_all(corpus, "\\t", " ")
    corpus = str_replace_all(corpus, " +", " ")

    fileConn<-file("all_comments_prepped.txt")
    writeLines(corpus, fileConn)
    close(fileConn)

This creates a file (all_comments_prepped.txt) that has the cleaned-up corpus ready for modeling.

## Creating the Model

This is one line once the text is ready:

    model = train_word2vec("all_comments_prepped.txt",output="all_comments_vectors.bin",threads = 3,vectors = 100,window=12,force=T)

At this point you have both the files needed to run the app: the text file ends with "txt" and the model with "bin."
