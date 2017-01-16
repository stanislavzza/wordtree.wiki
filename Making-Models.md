## Cleaning the Corpus

There is no one way to clean up the text you're using, but here's some sample code that was used to prepare student peer review comments for analysis.

    library(dplyr)
    library(tidyr)
    library(stringr)
    library(tsne)
    library(tm)
    library(readr)

    setwd("D:/Research/PeerReview")

    corpus <- read.csv("Peer reviews.csv",allowEscapes=TRUE,as.is=TRUE)
    corpus <- corpus %>% filter(Grader_Role == "Student") %>%
      mutate( Comments = paste(P1T1_Text,P2T1_Text, P3T1_Text, P4T1_Text, P5T1_Text, Overall_Comments)) %>%
      select(Comments)
    corpus <- paste(corpus$Comments, collapse = " ")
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

This code doesn't "fix" apostrophes, which you might want to do. At the end of it, it creates a file (all_comments_prepped.txt in this case) which has the cleaned-up corpus ready for modeling.

## Creating the Model

This is one line once the text is ready:

    model = train_word2vec("all_comments_prepped.txt",output="all_comments_vectors.bin",threads = 3,vectors = 100,window=12,force=T)

At this point you have both the files needed to run the app: the text file ends with "txt" and the model with "bin."
