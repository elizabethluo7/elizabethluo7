# Semantic search for Penn Dining

**CIS 5300 · Team project · Sentence embeddings and model distillation**

How should a dining app answer “something crunchy” when that word never appears in the dish name? We compared eight retrieval systems using 27,661 recipes, 80 queries and 8,824 human relevance judgments.

## Making a smaller encoder

We trained a model to associate dish names with recipes, then distilled its embeddings into a three-layer encoder. We added 15,118 short phrases to better approximate the way people search.

| Model | Ranking quality (nDCG@50) | Weights | Query encoding |
| --- | ---: | ---: | ---: |
| Pretrained Sentence-BERT | 0.532 | 86.7 MiB | 2.5 ms |
| Three-layer student with phrases | 0.568 | 35.7 MiB | 1.3 ms |

Times measure single-query encoding on an Apple M4 CPU with two threads. The smaller model used 59% less storage. The paired bootstrap interval for its ranking advantage over Sentence-BERT included zero, so the strongest finding was the reduction in resource use.

With the student architecture held fixed, adding search phrases raised mean nDCG@50 from 0.546 to 0.568.

[Back to portfolio](https://github.com/elizabethluo7)
