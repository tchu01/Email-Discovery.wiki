# Report For Discovery of Interesting Facts from Presidential Emails. 
### Authors: Timothy Chu, Sean Bayley, Cody Hunt
### Class: Cal Poly, CSC 582, Natural Language Processing, Prof. Foaad Khosmood
### Corpus: New Hampshire Voter Email Corpus 2016

## Preprocessing
For the preprocessing step, we used the mailbox module provided by Python3 to parse the mbox format. This module gave easy access to the email subjects, dates, and email bodies/payloads. For each candidate, we stored a dictionary where the key was a date, and the value was another dictionary which could be accessed for things like subject, word_tokens, sent_tokens, and payload.

We also implemented a caching scheme to speed up computation for separate runs using the pickle module.

## Interesting Fact 1:
For the first interesting thing, we built a classifier to try and determine if popular sayings in emails were enough to differentiate who sent which email. This was accomplished through the use of n-grams (in particular, 4-grams). We controlled for n-grams with sayings like “Vote for Trump” or “Hillary for President” by removing any n-grams which mentioned the name of the candidate. In addition, we also controlled for sayings like “Sent by Subscriber A” by removing the ends of email payloads, since these were typically located at the end of the email body. These had to be removed as well, since there was typically a direct connection between a subscriber and who the presidential candidate was. Over 5 test runs, we achieved an accuracy of 0.8496. 

Noteable/Interesting n-grams for training set:
* (“make”, “america”, “great”, “again”) - Trump & Christie
* (“$”, “50”, “,”, “$”) - Bush
* (“>”, “chip”, “in”, “$”) - Kasich
* (“,”, “not”, “the”, “billionaires”) - Sanders
* (“are”, “not”, “tax”, “deductible”) - Clinton

## Interesting Fact 2:


## Visualization:
![Candidate Sentiments (flat)](https://github.com/tchu01/Email-Discovery/raw/master/results/sentiment_flat.png)
![Candidate Sentiments (bar)](https://github.com/tchu01/Email-Discovery/raw/master/results/sentiment_bar.png)
![Candidate Sentiments (line)](https://github.com/tchu01/Email-Discovery/raw/master/results/sentiment.png)