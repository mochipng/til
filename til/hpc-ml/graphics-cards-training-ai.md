<div align="right"><i>GPUs VS CPUs</i><br> Wednesday December 16th, 2026</div>

# GPUs and Training AI 

---
What makes Graphics Processing Units (GPUs) made for gaming so good for training Artificial Intelligence?

To put it simply, **training is mostly one simple operation**, where you repeat a step billions of times, which a **GPU can do thousands of at a time**.

The specific operation is called **matrix multiplication**, where you multiply the rows of one grid by the columns of another and add up the results to make a new one. 

For AI, this is helpful for neural networks, where one grid holds the input (turned into numbers or embeddings) and the other holds the weight of how much each input matters. **When training, each layer multiplies them together, and you adjust the weights over time to improve its answers**.

Gaming GPUs specifically need similar math to render millions of pixels at once, often 60 or more times per second, revealing them as an already well-suited solution.

## Why not just use a CPU?

While CPUs contain a small number of powerful cores, GPUs contain many simpler cores, often in the thousands.

>[!NOTE]
> Neither is simply "faster", but the GPU often is the one to handle big batches of similar work.