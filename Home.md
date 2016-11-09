# Report For Discovery of Interesting Facts from Presidential Emails. 
### Authors: Timothy Chu, Sean Bayley, Cody Hunt
### Class: Cal Poly, CSC 582, Natural Language Processing, Prof. Foaad Khosmood
### Corpus: New Hampshire Voter Email Corpus 2016
### Takeout3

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

We wanted to investigate the way candidates express sentiment about their opponents. Mentions were defined as a sentence containing the last name of a candidate (e.g., ‘Trump’, ‘Clinton’, ‘clinton’). Emails that did not contain any mentions were discarded. Each email containing at least one mention was transformed into a sentiment-vector [si_1, si_2, …, si_N] with N = 12 (the total number of candidates). Each “si” represents the sentiment expressed for a particular candidate. Sentiment was calculated using NLTK’s sentiment intensity analyzer to measure compound sentiment. Compound sentiment is a real value between [-1, 1], where -1 is extremely negative and 1 is extremely positive. Before classification, we removed all candidates who did not express at least 100 sentiments about their opponents.

Of the 7 candidates remaining, we achieve average scores of 0.82, 0.76, and 0.77 for precision, recall, and f1 respectively. We suspect that this is (in large part) due to the fact that more often than not candidates express extremely positive sentiments about themselves. To investigate this, we performed the same classification task, but rather than sentiment, we simply summed up the number of mentions for each candidate. We achieve similar (though not as good) results. 

We have demonstrated that
a) we can accurately classify candidates based on sentiment
b) we can accurately classify candidates based on number of mentions

These findings indicate that candidates are consistent in their sentiment expression about themselves and their opponents.

## Visualization:
We offer three visualizations for mention-sentiment analysis: a "flat" visualization that shows how closely related candidates are (on average) based on sentiments expressed by opponents; a bar chart that shows how each candidate feels about their opponents; and a standard line-graph that shows how a candidates sentiment fluctuates with respect to their opponents. 
![Candidate Sentiments (flat)](https://github.com/tchu01/Email-Discovery/raw/master/results/sentiment_flat.png)
We normalized (average) mention-sentiment to within the range [-5, 5]. Based on these results, it appears as if Republican candidates are 1) more likely to express positive sentiment about themselves and 2) more likely to express positive sentiment about their fellow republican opponents. 
![Candidate Sentiments (bar)](https://github.com/tchu01/Email-Discovery/raw/master/results/sentiment_bar.png)
Here we can see two interesting things: 1) Sanders expresses more positive sentiments about Clinton than himself; 2) Fiorina expresses more positive sentiments about Cruz than herself. 
![Candidate Sentiments (line)](https://github.com/tchu01/Email-Discovery/raw/master/results/sentiment.png)
From this graph, we can clearly see that Cruz, Rubio, and Kasich are extremely negative about all opponents. 