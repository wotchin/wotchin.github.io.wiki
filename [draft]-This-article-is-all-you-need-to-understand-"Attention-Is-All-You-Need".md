## motivation 
1. The dominant sequence transduction models are based on RNN or CNN but they are totally complex 
2. Attention mechanisms are more parallelizable and requiring significantly less time to train
3. Multi-Head Attention leverages matrix computation, unleashing GPU potential.

## takeaways
1. Proposed a new simple network architecture, the Transformer, based on attention mechanisms
2. Self-attention, sometimes called intra-attention is an attention mechanism relating different positions of a signel sequence in order to compute a representation of the sequence. 

## encoder-decoder architecture
- auto-regressive, consuming the previously generated symbols as additional input when generating the next.
- 

## transduction model
In the paper, the authors compared with some exiting models, e.g., ByteNet and ConvS2S. In this article, we're going to elaborate on these classical innovations. 


## 