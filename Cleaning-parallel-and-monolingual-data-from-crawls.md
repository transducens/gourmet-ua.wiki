# Cleaning parallel and monolingual data from crawls

## Train bicleaner corpus

`cat data/regressor/data | bicleaner-train -m bicleaner_model/METADATA  -c bicleaner_model/CLASSIFIER -s tr -t en -d data/model/tr.dic.gz -D data/model/en.dic.gz --classifier_type random_forest --noisy_examples_file_sl data/dirty/data.tr --noisy_examples_file_tl data/dirty/data.en -g 50 -w 50 --lm_file_sl bicleaner_model/tr.lm --lm_file_tl new_bicleaner_model/en.lm`

## Steps to sort a monolingual corpus by character language model perplexity
-------------------------------------------------------------------------

1. Create a pseudo-tokenized version of the corpus: each character is a token
`cat $CORPUS | python3 -c 'import sys
for line in sys.stdin:
    line=line.rstrip("\n")
    print(" ".join([c if c != ' ' else "SPACE" for c in line]))' > $CORPUS.tolm`

2. Score corpus with LM
`/home/vmsanchez/kenlm/build/bin/query  -v sentence new-bicleaner-model/sw.lm < $CORPUS.tolm | head -n -4  | cut -f 2 -d ' ' > $CORPUS.scores.clean`

3. Normalize scores by length
`paste $CORPUS.scores.clean $CORPUS.tolm | python3 norm-scores.py > $CORPUS.scores.norm`

4. Sort corpus by normalized score
`paste $CORPUS $CORPUS.scores.norm | LC_ALL=C sort -nr -k2,2 -t '        ' > $CORPUS.lmsorted`

Removing lines with more than 50% non-alphabetical characters
--------------------------------------------------------------

`python3 remove-non-alpha.py < $CORPUS > $CORPUS.retainedlines
python3 retain-lines.py $CORPUS.retainedlines <  $CORPUS > $CORPUS.removednonalpha`
