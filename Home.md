Introduction
============

Motivation
----------

One of the more common tasks in Natural Language Processing(NLP) is the comparison of sentences phrases or texts. In these cases we are often interested in the semantic similarity of sentences. The semantic similarity has to be distinguished from the syntactic similarity. While the semantic similarity concerns the content, the syntactic similarity is measuring structural similarity. It should however be noted that, while these are different measures, the syntax has bearing on the content. Therefore a simple analysis of the meaning of the words in a sentence is not necessarily sufficient, for understanding it's meaning.

**Examples 1 (deep structure changes):**

-   Let's finally eat grandma!
-   Let's finally eat, grandma!

In the first case we are encouraged to eat our grandmother, while in the second example we are encouraging our grandmother to eat. These sentences consist entirely of identical words, but a simple change in punctuation completely changes the meaning. It is worth noting that not every syntactical change transforms a sentence's meaning.[1]

**Examples 2 (negation):**

-   I do **not** want to eat your badly cooked stew!
-   I do want to eat your badly cooked stew!

In this example the sentences are identical except for the negation in the first sentence. Here it is not obvious whether we think these sentences are similar, because they share so much or whether we say the are the most different possible sentences because they mean the exact opposite of each other. The relationship between two sentences is called entailment.

**Examples 3 (relatedness vs. similarity):**

-   The goalie scored the deciding a goal in overtime.
-   The fans in the north curve were going wild.

These two sentences are definitely related and are even likely to follow one another but are not really similar to one another.

We will refer to these characteristics as structural sensitivity, negation sensitivity and relatedness vs. similarity. In natural datasets a tendency towards relatedness instead of similarity will usually result in little negation sensitivity and little sensitivity to deep structure changes.

In different situations we might be interested in different characteristics and of similarity. It would therefore be helpful to have a benchmark that not only allows us to determine the absolute performance of an algorithm, but one that is also easily expandable enough to get a more in depth insight into what the algorithms actually measure.

The Architecture
================

The Datasets
------------

There is a template class for loading custom datasets. This would be done the following way:

-   run the load\_custom function

**Parameters:**

-   path\_train : path to the file containing the training data.
-   path\_test : path to the file containing the test data.
-   data\_cols : Indices of the columns containing the sentences as a list.
-   score\_col : Index of the column in the file containing the scores.
-   id\_col : Index of the column in the file containing the ids.

### Preimplemented Datasets

We preimplemented the loading of two essential datasets, the SICK and STS datasets. It was verified, that the python benchmark gives the same evaluation results as the provided perl scripts.

#### SICK

The [data](http://alt.qcri.org/semeval2014/task1/index.php?id=data-and-tool) and paper[2]. Concerning the three characteristics from above, the SICK dataset:

-   should not be very sensitive to deep syntax changes
-   is not sensitive to negation
-   does measure relatedness

#### STS

The [data](http://alt.qcri.org/semeval2015/task2/index.php?id=data-and-tools) and paper[3][4]. Concerning the three characteristics from above, the SICK dataset is:

-   should be sensitive to deep syntax changes
-   is sensitive to negation
-   does not aim to measure relatedness

The Algorithms
--------------

There is a template class for implementing custom algorithms. The following functions need to be implemented:

-   train(self, in\_dataset, in\_score)
-   create\_vec(self, in\_line)
-   compare(self, a, b)

#### train(self, in\_dataset, in\_score)

If no training is require the train() function can be implement by passing. The train function should be used to train the algorithm. To do this two parameters are passed to the function:

-   in\_dataset: A list containing two lists of strings these represent the sentence pairs.
-   in\_score: A list of floating point values respresenting the score for each pair.

#### create\_vec(self, in\_line)

This function needs to be implemented! It receives the strings in the data set one by one and should return something the algorithms compare function can compare. Parameters:

-   in\_line: A string.

### Preimplemented Algorithms

#### Metrics

![Euclidean vs. Cosine Distance](eucos.png "fig:Euclidean vs. Cosine Distance") For the bag of words model implementations the following 3 similarity metrics were implemented:

-   Cosine similarity: $\\frac{AB}{\\|A\\|\\|B\\|}$
-   Jaccard similarity: $\\frac{A\\cap B}{A\\cup B}$
-   Euclidean similarity: $1-\\sqrt{\\sum{x\_i^2}}$

Generally in language processing the cosine similarity is the preferred similarity metric since it doesn't consider vector length. If we consider vector length then document/sentence length becomes a relevant factor, which is usually not desired.

#### Bag of Words

There are two implementations of the Bag of Words model.

##### Regular Expression Based

Regular expressions are used to create a bag-of-words.

##### lemmatized

The words of each sentence are converted into [spaCy](https://spacy.io/) tokens in this model and than replaced by the lemma of each token.

**stopword filtering**

For both approaches spaCy's stopword list can used to filter out stopwords.

#### Word2Vec

The Word2Vec[5] implementation is based on spaCy's Word2Vec model and spaCy's similarity function (cosine) is used.

#### BERT

The [spaCy-transformers](https://github.com/explosion/spacy-transformers) BERT[6] model is loaded and spaCy's similarity function (cosine) is used.

#### Doc2Vec

The number of sentences available is probably not even close to being sufficient for training the model. Other works suggest using millions of sentences. For future work allowing external training data or creating a pretrained Doc2Vec model might be a consideration.

#### Word Mover's Distance

The [GoogleNews-vectors-negative300](https://code.google.com/archive/p/word2vec/) Word2Vec model is loaded and then the word mover's distance is used as a similarity metric. This excessively large (1.5 GB) model did deliver the best results of the pretrained models, but does take prohibitively long to load. Other models like the [glove-300](https://nlp.stanford.edu/projects/glove/) do load quicker but do deliver slightly worse results.

#### MaLSTM

I implemented a Manhattan LSTM closely following a [“medium article”](https://medium.com/mlreview/implementing-malstm-on-kaggles-quora-question-pairs-competition-8b31b0b16a07). Since this article describes the implementation and reasoning in a lot of detail I'm not going to do the same again. Here are the main changes I made to the articles implementation and experimented with:

-   Trained the word embeddings on the data set as suggested in the improvements section.
    -   This resulted in a significant improvement.
-   Tried using glove 300 as suggested by Tai et al.[7]
-   Increased the embedding dimension to 512.
    -   Helps a lot.
-   Took advantage of gensims Word2Vec implementation that allows parallelizing of the training.
-   Made use of Keras validation\_split function instead of spliting by hand.
-   Adjusted the code to work within the framework I created.

Solely the training datasets provided in the STS and SICK tast are not sufficient to train a MaLSTM. [8][9] Interestingly there is no mention of additional training data in Tai et al.[7] I discovered the same when implementing one for the benchmark. While I was able to achieve accuracy of ~0.84 on the [“Quora Question Pairs”](https://www.kaggle.com/c/quora-question-pairs) with out much work. The same implementation only achieved &lt;0.09 accuracy on the STS dataset. Let's look at the reasons for this:

-   The Quora Question Pairs training set is much larger. 404302 pairs compared to 8428 pairs.
-   The Quora Question Pairs set only distinguishes between two clases: 0,1; while STS/SICK 0-5 and 1-5 respectively.
    -   Importantly the ratings can take values between the integers. There are far more than 10 values between each integer step.

**Due to the lack of sucess in even training a MaLSTM no method for prediction is currently implemented, and thus the model can not be used for benchmarking.**

Usage
=====

The Standard Benchmark
----------------------

Running the standard benchmark is done in the following fashion.

1.  Run `python benchmark.py -r arguments`
    -   The arguments are:
        -   no argument: run all algorithms
        -   `bow`: Bag-of-Words model
        -   `bow_j`: Bag-of-Words model using Jaccard similarity as metric
        -   `bow_l2`: Bag-of-Words model using Euclidean similarity as metric
        -   `bow_s`: Bag-of-Words model using stopword filtering
        -   `bow_j_s`: Bag-of-Words model using stopword filtering and Jaccard similarity as metric
        -   `bow_l2_s`: Bag-of-Words model using stopword filtering and Euclidean similarity as metric
        -   `bow_l`: Bag-of-Words model using lemmatization
        -   `bow_ls`: Bag-of-Words model using lemmatization and stopword filtering
        -   `bow_j_l`: Bag-of-Words model using lemmatization and Jaccard similarity as metric
        -   `bow_j_ls`: Bag-of-Words model using lemmatization, stopword filtering and Jaccard similarity as metric
        -   `bow_l2_l`: Bag-of-Words model using lemmatization and Euclidean similarity as metric
        -   `bow_l2_ls_`: Bag-of-Words model using lemmatization, stopword filtering and Euclidean similarity as metric
        -   `spacy_w2v`: SpaCy's Word2Vec model
        -   `spacy_bert`: SpaCy transformer's BERT model
        -   `gensim_wmd`: Gensim's Word2Vec model and gensim's word mover's distance as metric
        -   `gensim_d2v`: Gensim's Doc2Vec model
2.  Results will be saved into: `./data/results.json`

A Custom Benchmark
------------------

1.  Create two files:
    1.  One for training
    2.  One for testing

    -   The first line of each file is assumed to be column names and will be discarded.
    -   Each file needs at least two entries.
    -   3 tab separated columns are necessary:
        -   sentence 1
        -   sentence 2
        -   similarity score

2.  run either:
    1.  `python benchmark.py -custom `“`path_to_train_file`”` `“`path_to_test_file`” to run the benchmark only on the custom dataset.
    2.  `python benchmark.py -r -custom `“`path_to_train_file`”` `“`path_to_test_file`” to run the benchmark on the standard and the custom datasets.

Visualisation
-------------

Once a benchmark has been run `python visualize.py` can be run to create the figures seen in the [results](Document_Similarity_Benchmark#Results "wikilink") section. The figures will be saved in the `./figs/`-subfolder.

Results
=======

Results on the SICK Dataset
---------------------------

<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sick_pear.png" title="fig:sick_pear.png" alt="sick_pear.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sick_spear.png" title="fig:sick_spear.png" alt="sick_spear.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sick_mse.png" title="fig:sick_mse.png" alt="sick_mse.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sick_train.png" title="fig:sick_train.png" alt="sick_train.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sick_run.png" title="fig:sick_run.png" alt="sick_run.png" width="900" />

Results on the STS Dataset
--------------------------

<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sts_pear.png" title="fig:sts_pear.png" alt="sts_pear.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sts_spear.png" title="fig:sts_spear.png" alt="sts_spear.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sts_mse.png" title="fig:sts_mse.png" alt="sts_mse.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sts_train.png" title="fig:sts_train.png" alt="sts_train.png" width="900" />
<img src="https://github.com/mylius/npl_similiarity_benchmark/blob/master/figs/sts_run.png" title="fig:sts_run.png" alt="sts_run.png" width="900" />

Results in table format
-----------------------

| alg                                                          | db   | traintime | runtime | pearson | spearman | mse   |
|--------------------------------------------------------------|------|-----------|---------|---------|----------|-------|
| BagOfWords regex                                             | sts  | 0.205     | 4.862   | 0.582   | 0.58     | 1.712 |
| BagOfWords regex eliminating stopwords                       | sts  | 0.212     | 5.18    | 0.61    | 0.607    | 1.608 |
| BagOfWords Lemmatized                                        | sts  | 62.602    | 68.896  | 0.565   | 0.563    | 1.752 |
| BagOfWords Lemmatized, Stopwords                             | sts  | 61.099    | 69.797  | 0.659   | 0.66     | 1.51  |
| BagOfWords regex jaccard distance                            | sts  | 0.202     | 10.994  | 0.378   | 0.403    | 2.452 |
| BagOfWords regex jaccard distance eliminating stopwords      | sts  | 0.194     | 11.124  | 0.416   | 0.447    | 2.651 |
| BagOfWords lemmatized jaccard distance                       | sts  | 61.275    | 75.759  | 0.383   | 0.38     | 2.356 |
| BagOfWords lemmatized jaccard distance eliminating stopwords | sts  | 65.331    | 78.277  | 0.448   | 0.46     | 2.182 |
| BagOfWords regex l2 distance                                 | sts  | 0.204     | 3.133   | 0.461   | 0.477    | 4.757 |
| BagOfWords regex l2 distance eliminating stopwords           | sts  | 0.197     | 2.999   | 0.473   | 0.521    | 4.391 |
| BagOfWords lemmatized l2 distance                            | sts  | 62.882    | 65.628  | 0.504   | 0.502    | 2.338 |
| BagOfWords lemmatized l2 distance eliminating stopwords      | sts  | 59.263    | 65.383  | 0.532   | 0.534    | 1.862 |
| spaCy W2V                                                    | sts  | 18.948    | 67.474  | 0.505   | 0.574    | 5.305 |
| spaCy Bert                                                   | sts  | 3.128     | 315.004 | 0.594   | 0.603    | 2.519 |
| gensim\_wmd                                                  | sts  | 1.125     | 12.48   | 0.272   | 0.29     | 4.33  |
| gensim\_d2v                                                  | sts  | 191.223   | 12.146  | 0.332   | 0.321    | 2.41  |
| BagOfWords regex                                             | sick | 0.102     | 7.889   | 0.571   | 0.537    | 0.84  |
| BagOfWords regex eliminating stopwords                       | sick | 0.077     | 7.894   | 0.579   | 0.537    | 1.039 |
| BagOfWords Lemmatized                                        | sick | 25.509    | 110.639 | 0.577   | 0.555    | 0.8   |
| BagOfWords Lemmatized, Stopwords                             | sick | 26.146    | 105.212 | 0.627   | 0.564    | 1.017 |
| BagOfWords regex jaccard distance                            | sick | 0.078     | 19.327  | 0.39    | 0.403    | 1.231 |
| BagOfWords regex jaccard distance eliminating stopwords      | sick | 0.079     | 19.885  | 0.513   | 0.518    | 0.963 |
| BagOfWords lemmatized jaccard distance                       | sick | 23.733    | 110.412 | 0.374   | 0.385    | 1.534 |
| BagOfWords lemmatized jaccard distance eliminating stopwords | sick | 23.719    | 111.327 | 0.526   | 0.526    | 0.974 |
| BagOfWords regex l2 distance                                 | sick | 0.08      | 4.807   | 0.408   | 0.471    | 3.788 |
| BagOfWords regex l2 distance eliminating stopwords           | sick | 0.076     | 4.732   | 0.316   | 0.505    | 3.475 |
| BagOfWords lemmatized l2 distance                            | sick | 23.807    | 98.714  | 0.426   | 0.484    | 3.618 |
| BagOfWords lemmatized l2 distance eliminating stopwords      | sick | 23.743    | 98.426  | 0.362   | 0.494    | 2.934 |
| spaCy W2V                                                    | sick | 18.471    | 100.629 | 0.666   | 0.565    | 1.231 |
| spaCy Bert                                                   | sick | 2.071     | 414.446 | 0.612   | 0.582    | 0.838 |
| gensim\_wmd                                                  | sick | 0.501     | 9.369   | 0.467   | 0.463    | 1.207 |
| gensim\_d2v                                                  | sick | 99.752    | 20.157  | 0.118   | 0.183    | 1.658 |
||

Discussion of Results
---------------------

The following things are of note:

-   Cosine similarity is the most useful similarity metric, as expected.
-   Stopword filtering improves the results, especially in the STS dataset.
      
    → Does stopword filtering grow more useful with sentence complexity?

-   Lemmatization delivers better results at a relatively huge, but absolutely tolerable penalty on training and run time.
-   SpaCy's Word2Vec models performs worse in STS, than SICK.
    -   This is could be due to Word2Vec models considering relatedness or more likely due to the STS sentences using non dictionary vocabulary.

      
    → It might be interesting to run bigger Word2Vec models on the STS dataset to figure this out.

-   Gensim's Word2Vec model with word mover's distance as a metric performs better than spaCy's Word2Vec model.
    -   Either word mover's distance is better in this specific use case or the bigger model works better, probably the later.
-   SpaCy-tranformer's BERT model performed worse than expected.[6]
      
    → Fine tuning Bert might be future work.

-   Doc2Vec did not have enough training data.

The Annotator
=============

Due to the problems discussed above, we decided to implement an alternative way to annotate data. The user is presented with one reference text and two text to compare to the reference. The user is than asked to decide, which of the two is more similar to the reference.

Python Annotator
----------------

### Usage

#### Setup

At the very end of the annotate.py the following lines can be found.

``` python
if __name__ == "__main__":
    db = Dataset("dataset_name")
    db.load_data("path_to_sentence_list")
    db.run_annot()
    db.evaluate()
```

Simply replace the “path\_to\_sentence\_list” with the correct path and run: `python annotate.py`

The annotations will be stored in the subfolder “./annotations/”.

This is intended to be setup once and the distributed to trial participants. Therefore the path is not passed as a command line argument, but rather preprogrammed for ease of use by the participants.

On the first start the expected scores will be calculated, these should be included in the files distributed to participants to reduce startup time.

#### Annotating

-   If you consider sentence 1 to be more similar to the reference sentence press 1.
-   If you consider sentence 1 to be more similar to the reference sentence press 2.
-   If you want to skip press S.
-   If you want to quit press Q.

Web Annotator
-------------

There is a MEVN-stack based web annotation app in the “[vue](https://vuejs.org/)\_annotation”-folder. To run the stack for development purposes on a local machine the following steps are necessary:

#### First time running

Default settings: \[port\] = 27017, \[database\_name\] = “annotations” and \[collection\_name\] = “sentences”

1.  Run a [mongodb](https://www.mongodb.com) server.
2.  Open the write\_dataset\_to\_local\_server.py and change the dataset path to a dataset of your choosing and make sure the \[port\], \[database\_name\] and \[collection\_name\] are correct.
3.  Run python write\_dataset\_to\_local\_server.py
4.  Navigate to “vue\_annotation/server” and run `npm install mongodb express body-parser cors`
5.  Skip if you left \[port\], \[database\_name\] and \[collection\_name\] at default. Otherwise open “vue\_annotation/server/routes/api/sentences.js” change lines 9, 10, 19, 40 according to configuration.
6.  Run `npm run dev`
7.  Navigate to “vue\_annotation/client” and run `npm install @vue/cli`
8.  Run `npm run serve`

#### Subsequent running

1.  Navigate to “vue\_annotation/server” and run `npm run dev`
2.  Navigate to “vue\_annotation/client” and run `npm run serve`

Future Work
===========

Improvements
------------

-   The BERT model should be able to perform better. (~0.8 pearson in SICK)
      
    → Fine tuning using transfer learning might be helpful.

-   Having more pretrained models would be interesting (MaLSTMs, Doc2Vec, etc.)
    -   Testing whether other Word2Vec models perform better on the STS, to determine whether WMD's good performance is down to the model or the metric.
-   Implementing more algorithms should be a future goal. (SkipThought, etc.)
-   Allowing/creating additional data would be interesting for MaLSTMs or Doc2Vec approaches.
-   Implement a prediction method for MaLSTM.

**The Annotator:**

-   Implement a way to directly use the annotated data for the benchmark.
-   Create a app/script to visualize the results of annotation.
-   Use PageRank[10] to calculate a similarity score between each reference sentence and the annotated sentences.

### Calculating Scores

The results for each reference sentence of the annotator can be interpreted as a directed weighted graph:

Nodes: Compared Sentences
Edges: From a node that is less likely to the reference to the one that is more likely
Edge weights: Number of annotations  

There are two approaches one can either sum the votes up subtracting the less popular annotation from the more popular or created edges in both directions, both should work. Once we have constructed such a graph can use the PageRank-Algorithm[10] to calculate a similarity ranking between each sentence and the reference.

Dataset Generator
-----------------

As mentioned in “Motivation” it might be interesting to have datasets with specific characteristics. An intereseting project for the future might be writing a script that generates custom datasets with these characteristics. Two fundamental approaches to generating sentences come to mind:

-   Generating them from a context-free grammar, for which [nltk](https://www.nltk.org/) offers a tool.
-   Crawling sources and using results of the crawl.

The second option is arguably the better one for the following reasons:

-   It allows the creation domain specific dataset creation.
-   Created sentences will resemble real world examples more closely.
-   Relatively easy to create related sentences.

But it does also have a downside:

-   It is more difficult to create specific characteristics in the data.

### Characteristics

In the following approaches for creating specific characteristics within the data are discussed. In general we will be discussing english sentences due to their comparatively simple grammar. Some of the discussed approaches may work for a multitude of languages, others won't.

**Structure sensitivity**

English is an especially interesting case since most grammatical cases are not conjugated, genetive and pronouns being the exception, making changes to the deep structure relatively simple. This means that the meaning of a sentence can be changed soley by reordering objects and or subject of a sentence, while other languages would require reconjugating. Both spaCy and nltk offer tools that allow us to identify the function of each element in a sentence. A sample implementation that identifies the relevant objects could look something like this:

``` python
import spacy
nlp = spacy.load("en_core_web_sm")
parsed_text = nlp("")

for token in parsed_text:
    #subject
    if token.dep_ == "nsubj":
        subject = token.orth_
    #indirect object
    if token.dep_ == "iobj":
        indirect_object = token.orth_
    #direct object
    if token.dep_ == "dobj":
        direct_object = token.orth_
```

SpaCy does include morph rules, but no completed morphological pipeline at this point. However writing a function that transforms pronouns and verbs should be trivial.

**Negation Sensitity**

For simple sentences that use an auxiliary verb either deleting the negation or adding a negation to the auxiliary verb should work. An implementation could look something like this.

``` python

def negate_sentence(sentence):
    neg_sentence = ""
    neg = False
    for token in nlp(sentence):
        if token.dep_ == "neg":
            neg = True
        else:
            neg_sentence += " {}".format(token.text)
    if neg:
        return neg_sentence
    else:
        neg_sentence = ""
    for token in nlp(sentence):
        if token.text == "aren't":
            neg_sentence += " are"
        elif token.text == "wasn't":
            neg_sentence += " was"
        elif token.text == "weren't":
            neg_sentence += " were"
        elif token.text == "don't":
            neg_sentence += " do"
        elif token.text == "doesn't":
            neg_sentence += " does"
        elif token.text == "didn't":
            neg_sentence += " did"
        elif token.text == "haven't":
            neg_sentence += " have"
        elif token.text == "hasn't":
            neg_sentence += " has"
        elif token.text == "hadn't":
            neg_sentence += " had"
        elif token.text == "won't":
            neg_sentence += " will"
        elif token.text == "wouldn't":
            neg_sentence += " would"
        elif token.text == "shouldn't":
            neg_sentence += " should"
        elif token.text == "ain't":
            neg_sentence += "am"
        elif token.dep_ == "aux":
            neg_sentence += " {} not".format(token.text)
        else:
            neg_sentence += " {}".format(token.text)
    return neg_sentence
```

**Relatedness vs. Similarity**

1.  Find related sentences by: Selecting sentences from the same document or crawling documents on similar topics
2.  Find interesting sentence pairs by running one of the models above
3.  Select the best sentence pairs by using human annotation on the preselection employing the Annotator

Sources
=======

<references />

[1] See Chomsky's (1965) work [“Aspects of the Theory of Syntax”](https://apps.dtic.mil/dtic/tr/fulltext/u2/616323.pdf) concerning the distinction between deep structure and surface structure.

[2] Marelli et al. (2014) [“SemEval-2014 Task 1: Evaluation of Compositional Distributional Semantic Models on Full Sentences through Semantic Relatedness and Textual Entailment”](http://alt.qcri.org/semeval2014/cdrom/pdf/SemEval001.pdf)

[3] Agire et al. (2012) [“SemEval-2012 Task 6: A Pilot on Semantic Textual Similarity”](https://www.aclweb.org/anthology/S12-1051.pdf)

[4] Agirre et al. (2015) [“SemEval-2015 Task 2: Semantic Textual Similarity,English, Spanish and Pilot on Interpretability”](https://www.aclweb.org/anthology/S15-2045.pdf)

[5] Thomas Mikolov et al. (2013) [“Computing numeric representations of words in a high-dimensional space”](https://patents.google.com/patent/US9037464B1/en)

[6] Devline et al. (2018) [“BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding”](https://arxiv.org/abs/1810.04805)

[7] Tai, Socher & Manning (2015) [“Improved Semantic Representations FromTree-Structured Long Short-Term Memory Networks”](https://arxiv.org/abs/1503.00075)

[8] Kiros et al. (2015) [“Skip-Thought Vectors”](https://arxiv.org/abs/1506.06726)

[9] J Mueller, A Thyagarajan (2016) [“Siamese Recurrent Architectures for Learning Sentence Similarity”](https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/download/12195/12023)

[10] Page et al. (1999) [“The PageRank Citation Ranking: Bringing Order to the Web.”](http://ilpubs.stanford.edu:8090/422/)