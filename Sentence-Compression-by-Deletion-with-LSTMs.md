## Summary
- Tried to compress sentences into shorter forms by using LSTM
- Evaluated the system with the data constructed by [[Filippova and Altun|Overcoming the lack of parallel data in sentence compression]] (2013)

## Method
- LSTM outputs a label to decide if the current word should be dropped

## Evaluation
### Automatic Evaluation
- In F1 measure, LSTM+PAR+PRES (what is PRES?) worked best among the MIRA baseline and three proposed methods
- The basic LSTM method worked best to mimic the gold-standard sentences, reproducing 38% of those
### Manual Evaluation
- LSTM+PAR+PRES worked worse in manual evaluation
- Authors interpreted this phenomenon as meaning that LSTM+PAR+PRES was optimized for the one single gold-standard sentence (but this seems not to explain why LSTM+PAR+PRES did not work well in manual evaluation)