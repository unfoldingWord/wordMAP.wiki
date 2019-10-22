* **Primary Text**: The original biblical texts (traditionally referred to as "source text").
* **Primary Language**: The language used in a `primary text`.
* **Secondary Text**: The translation of a `primary text`.
* **Secondary Language**: The language used in a `secondary text`. See also `gateway language`.
* **Gateway (Secondary) Languages**: Those languages that compose the minimum set of trade languages in the world. See also `secondary language`.
* **Ternary Text**: The translation of a `secondary text`.
* **Ternary (Minor) Language**: A non-trade language spoken by a small group of people. i.e. a language that is not a `gateway language`. Also, the language used in a `ternary text`.
* **Token:** A unit of text within a sentence such as a word or punctuation.
* **n-gram (word or phrase)**: A contiguous sequence of n tokens from a given sample of text. An n-gram containing a single token is referred to as a "unigram"; two tokens is a "bigram", etc. For example: "hello" is a unigram, while "hello world" is a bigram.
* **Unaligned Sentence Pair**: A sentence in two languages that need to be aligned. e.g. a sentence from a primary text and secondary text.
* **Alignment**: Two individual `n-grams` that have been matched from two texts. e.g. from a primary text and secondary text.
* **Saved Alignment (Alignment Memory)**: An alignment that has been approved/corrected by the user.
* **Engine**: Contains a index of every permutation of possible `n-gram` `alignments`. And an index of `saved alignments`.
* **Corpus**: The input dataset which is the primary and secondary text given as a list of `unaligned sentence pairs`. This is used in training the engine. Note: This is not input directly provided by the user.
* **Tokenization**: Separating a sentence into individual words and punctuation.
* **Normalization**: A text might use characters from multiple utf8 standards to represent the same visual character. The process of normalization reduces visual character representation to a single utf8 character. A text using a single utf8 standard is considered normalized.

> **Note:** it is important to understand that *our* definition of n-grams is "contiguous". It is possible
> and even beneficial to support non-contiguous n-grams, however this greatly
> increases the resources required by the system.
