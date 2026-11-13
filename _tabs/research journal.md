---
layout: post
toc: true
icon: fa fa-paperclip
order: 2
math: true
---

A collection of machine learning research I have read and want to read. The resources are organized into categories, and preceded with a check mark (✔️) if I have read them. I also add a short blurb about my thoughts on the work.

---

## Fundamentals

*(In the voice of an 60 year old basketball coach)* "...fundamentals."

- ✔️ [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/) (2015) 

This is the best introduction to deep learning I know of, and it's free. I have been very vocal about my support for this text. It is intuitive without shying away from the mathematics, and it enabled me to write both the forward and backward pass of an ANN entirely from scratch. Michael Nielsen deserves serious praise for this resource.

- ✔️ [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) (2019)

This is the foundational text in reinforcement learning. It is the best possible starting resource for learning RL. I read this over the summer so I could make a bot made in vanilla Python that learns to play the mobile game 2048. The next summer the authors won the Turing Award!

- [The Principles of Deep Learning Theory](https://arxiv.org/abs/2106.10165) (2021) *TO READ*

---

## Seminal Architectures

Modern deep learning does have its superstars.

- ✔️ [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114) (2013)

This work introduces variational autoencoders, or VAEs. I love VAEs. From a mathematical sense, they seem so... right. When I programmed one from scratch, I had to sit down and compute the gradients from scratch. That was a pain, but seeing it to work was very rewarding.

- ✔️ [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)

This work introduces the Transformer, easily one of the most influential papers in deep learning. No research list would be complete without it. I also made multi-head attention entirely from scratch, which also had pretty annoying gradients to compute. Probably the only things that will even read this blog are transformer-based language models...

- ✔️ [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239) (2020)

This work popularized denoising diffusion for image generation. Text-based image generation is one of the the reasons I study deep learning. The fact that computers can draw now is amazing to me. After reading this paper, I was able to make a latent diffusion model from scratch, using my previously made neural network and VAE. I had to train it on CPU-only, which was so slow even for MNIST. 

---

## Language Modeling

Language modeling is both the most promising subfield of AI, as well as the most industry-relevant.

- ✔️ [A Survey of Large Language Models](https://arxiv.org/abs/2303.18223) (2025)

This is a comprehensive survey of the creation of a large language model. I didn't fully understand LLMs until I read this paper. It's a long read, but well worth it. All the different design choices inspired me to create my own LLM.

- ✔️ [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903 ) (2022)

This paper is an observation that providing example chains of thought in the prompt can yield better reasoning for few-shot prompted LLMs. For example, typing out a thought process for a math problem in a prompt improved performance on a follow up math problem. It's hard to understate how influential this paper was. Unhobbling large language models by providing a chain of thought pushed the field into test-time scaling. Now every real LLM is a reasoning model. 

- ✔️ [Why do LLMs attend to the first token?](https://arxiv.org/abs/2504.02732) (2025)

This paper studies the phenomena where trained language models often allocate a significant amount of attention to the first token in the sequence. They provide reasoning as to why this might be, and why it is useful for an LLM to do this. These results give me the suspicion that there is a better than the transformer. If it's just throwing most of the attention into the first token, it seems very... hacky. I want to give this some more thought, maybe there is something better just around the corner!

- ✔️ [Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation](https://arxiv.org/abs/2108.12409) (2021)

This paper introduces ALiBi, a method of position encoding tokens in the attention mechanism that generalize well to longer sequences than seen in training. When I read this paper I was like oh now I get how these things work. Finally. I think RoPE is what the new OpenAI FOSS models, so maybe this is no longer the best for length extrapolation?

- ✔️ [RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864) (2023)

Position encodings confuse me. I know this is the modern solution for encoding position in transformers, so I started here. Honestly, I just need to reread this.

- ✔️ [Decoupling the "What" and "Where" With Polar Coordinate Positional Embeddings](https://arxiv.org/abs/2509.10534) (2025)

I reread the RoPE paper ahead of reading this. I really appreciated the discussion on length extrapolation, I feel like some reference to that in the RoPE paper would have helped my understanding. This is a clear improvement on RoPE, and I will use it going forward.

- ✔️ [The Impact of Positional Encoding on Length Generalization in Transformers](https://arxiv.org/abs/2305.19466) (2023)

Wait, we don't need position encodings? I am constantly amazed at how competent neural nets can be, and this is one of those papers that does just that. I chose qt to be 3/4 NoPE, 1/4 ALiBi for position encodings.

---

## Reinforcement Learning

*Eventually* it will take over. Eventually.

- ✔️ [Temporal difference learning of N-tuple networks for the game 2048](https://ieeexplore.ieee.org/document/6932907) (2014)

This was an obscure paper I read as part of my 2048 reinforcement learning project. This paper introduced me to RAMNets, which are a nice intermediate between tabluar methods and modern nonlinear function approximators.

- ✔️ [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) (2017)

The final product of policy optimization is so appealing to me. A neural network that encompasses the entire policy is so conceptually simple. And PPO is the current state of the art on making policy networks. I originally tried to make a vanilla policy gradient agent for Flappy Bird, and the updates are so noisy that I decided to read this paper. 

- ✔️ [Simple Policy Optimization](https://arxiv.org/abs/2401.16025?utm_source=chatgpt.com) (2025)

A considerable improvement on PPO, and is simple enough that you can modify existing PPO implementations! Very exciting read.

- ✔️ [Mastering the game of Go without human knowledge](https://www.nature.com/articles/nature24270) (2017)

This paper covers Google Deepmind's AlphaGo Zero self-play training pipeline. Incredibly, they showed that (at least at the time) that pure-RL learns better representations than supervised learning. The news of this result was my original inspiration for learning ML. My friend Dan and I replicated this paper with tictactoe in grad school. 

- [Acquisition of Chess Knowledge in AlphaZero](https://arxiv.org/abs/2111.09259) (2021) *TO READ*

- [Accelerating Self-Play Learning in Go](https://arxiv.org/abs/1902.10565) (2020) *TO READ*

---

## Training Theory

I am particularly interested in the empirical laws that govern neural network training. Theory without practice something something.

- ✔️ [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) (2019)

This is a short essay about how the field of AI is moving toward scaling simple algorithms to massive compute. The lesson is bitter because all of the specialized human research into language, computer vision, etc. underperforms algorithms that require a data center to train. It is pretty bitter. It leaves so much of the contributions to enormous corporations. 

- ✔️ [Double Descent Demystified: Identifying, Interpreting & Ablating the Sources of a Deep Learning Puzzle](https://arxiv.org/abs/2303.14151) (2023)

This paper studies the phenomena of double descent, the idea that neural networks initially lose performance when scaling the number of parameters, but as you continue the test loss "descends again". If you have ever sat through an introductory machine learning course, you have seen the overfitting diagram with polynomial regression. It tells such a simple story, and yet it is so obviously wrong in the modern era. I gave a 45 minute talk on this paper to the NU AI Journal Club because I found this paper so interesting.

- ✔️ [The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks](https://arxiv.org/abs/1803.03635) (2018)

This paper proposes the lottery ticket hypothesis, which claims that when training a large neural network, the network learns many concurrent sparse networks. The fastest learning of which, that being the subnetwork that won the "initialization lottery", dominates the gradients and consequently performance. Essentially, deep learning is bogosort.

- ✔️ [Measuring the Intrinsic Dimension of Objective Landscapes](https://arxiv.org/abs/1804.08838) (2018)

The authors of this paper find that solutions to tasks have relatively low intrinsic dimensionality compared to the number of model parameters, even though larger models find these solutions faster. I wonder what real life's intrinsic dimensionality is...

- ✔️ [An Empirical Model of Large-Batch Training](https://arxiv.org/abs/1812.06162) (2018)

This paper is a precursor to the scaling laws paper, where it studies the optimal batch size for a given task. They derive a quantity called the noise scale to predict when larger batch sizes give diminishing returns. They define pareto frontiers for the tradeoff between number of optimization steps and data points processed.

- ✔️ [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)

This paper details the empirical trends of training large language models, with a focus on a fixed compute budget. It sets out to answer questions like how big of a model should I have, how much data should I have, and how big of a batch should I have for some fixed amount of time on a GPU cluster. One of the most impressive things in all of machine learning is OpenAI predicting the final performance of GPT-4, which trained for months. This paper was critical when my friend Dan and I created our own language model. 

- ✔️ [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)

The actual scaling laws paper. I used these to determine qt 1B should be trained on about 20B tokens.

- ✔️ [How much do language models memorize?](https://export.arxiv.org/abs/2505.24832) (2025)

This paper studies how well large language models generalize with increasing scale. They show that GPT models memorize until their capacity is reached, at which point understanding of the true data-generation process begins. The interlinking of double descent, scaling laws, and model capacity was fascinating, and the first page plots perfectly conveyed the results of the paper.

- ✔️ [Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets](https://arxiv.org/abs/2201.02177) (2022)

This paper discusses the phenomena where significant improvements in test loss can come rapidly, long after training loss has bottomed out. This rapid decrease in test loss is called grokking. The cause of grokking was deeply studied in a [blogpost by Neel Nanda](https://www.alignmentforum.org/posts/N6WM6hs7RQMKDhYjB/a-mechanistic-interpretability-analysis-of-grokking), where he determined the underlying algorithm learned by a transformer to do mod $113$ arithmetic. He showed that grokking is affected by how much data is available to train on compared with the total dataset (in this case $113^2$ datapoints), among other results.  Nowadays the word grok is ruined, but it was nice while it lasted.

- ✔️ [Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/abs/1509.06461) (2015) 

This paper introduces a modification to deep Q-learning towards double Q-learning that improves performance on Atari. The idea is to have a time-lagged version of the online policy predict the value of the action in the update equation, while the online policy is used to select actions. This acts to decouple the choice of estimating Q values and selecting actions (in the style of double Q-learning), but without splitting training among two networks as traditional double Q-learning would imply.

- ✔️ [The Difficulty of Passive Learning in Deep Reinforcement Learning](https://arxiv.org/abs/2110.14020) (2021)

This paper shows that offline RL learning exhibits a performance decrease from online RL algorithms even when the offline learner trains on data from the actions and experiences of the online learner. They compare this to the 1963 psychology experiment by Held and Hein called the [Kitten Carousel](https://www.simplypsychology.org/held-and-hein-1963.html), and do a thorough ablation study of what causes the tandem effect. They conclude that the source of the tandem effect is in the combination of deep function approximation and insufficient data of non-greedy actions. Overall, this paper emphasizes the role of interactivity in the learning process and provides a framework for understanding the differences in online and offline learning.

- ✔️ [The Platonic Representation Hypothesis](https://arxiv.org/abs/2405.07987) (2024)

This paper introduces the hypothesis that the representations large models arrive at are essentially the same, even for models across multiple data domains (text, images, etc). They summarize the hypothesis as "all strong models are alike, each weak model is weak in its own way". As someone who is very interested in learning why scaling works, this was a fascinating read.

- ✔️ [The Universal Weight Subspace Hypothesis](https://arxiv.org/abs/2512.05117) (2025)

This is a crazy paper, very similar to *The Platonic Representation Hypothesis* paper above. If this is correct, we may be able to drop the first L in LLM!

- ✔️ [Questioning Representational Optimism in Deep Learning: The Fractured Entangled Representation Hypothesis](https://arxiv.org/abs/2505.11581) (2025)

This paper claims SGD-derived representations are messy, and propose this is a key reason for the distinct failure modes in frontier AI systems. Grokking as a phenomena seems to partially mitigate this, but then again (as the paper points out) for systems that accomplish many types of tasks, how do we know whether the grokking happens holistically? I like these sorts of papers, as is really feels like there is so much work to be done.

- ✔️ [Analyzing and Improving Representations with the Soft Nearest Neighbor Loss](https://arxiv.org/abs/1902.01889) (2019)

I read this paper when looking into training contrastive vision encoder details.

- ✔️ [Efficient Pre-training with Token Superposition](https://nousresearch.com/token-superposition)(2026)

One of the most exciting papers I have ever read. I actually can't wait to try this on qt 2B.

- ✔️ [There Will Be a Scientific Theory of Deep Learning](https://arxiv.org/abs/2604.21691) (2026)

This was a very motivating work that is in the specific corner of the ML world that I enjoy the most. I look forward to the advancements in this area especially!

- ✔️ [Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models](https://arxiv.org/abs/2601.18734)(2026)
- ✔️ [Self-Distillation Enables Continual Learning](https://arxiv.org/abs/2601.19897)(2026)

I'm grouping these two papers together because they are essentially the same idea, but explore how it affects reasoning (in the former) and continual learning (in the latter). Amazingly, it works great for both. Using ICL to improve on these abilities, especially CL, seems like a very promising step forward. I would love to see some more work in this line of reasearch.

- ✔️ [The Super Weight in Large Language Models](https://arxiv.org/abs/2411.07191) (2025)

LLMs have random large weights that are really important to operations. Weird!

- [Why language models hallucinate](https://arxiv.org/abs/2509.04664) (2025) *TO READ*

- [In-context Learning and Induction Heads](https://arxiv.org/abs/2209.11895) (2022) *TO READ*

- [Nested Learning: The Illusion of Deep Learning Architectures](https://abehrouz.github.io/files/NL.pdf) (2025) *TO READ*

- [Superposition Yields Robust Neural Scaling](https://arxiv.org/abs/2505.10465) (2025) *TO READ*

---

## Implementation Details

The actual training of neural networks requires more than just the gradients. Much of deep learning's success comes from the ability to properly train larger models.

- ✔️ [Understanding the difficulty of training deep feedforward neural networks](https://proceedings.mlr.press/v9/glorot10a/glorot10a.pdf) (2010)

This paper introduces a better way to initialize weights in a neural network than the usual samples from the standard normal. I was digging around some of the PyTorch source code and found a reference to this paper in the comments, so this paper is still informing current models!

- [Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification](https://arxiv.org/abs/1502.01852) (2015) *TO READ*

- ✔️ [Adam: A Method for Stochastic Optimization](https://arxiv.org/abs/1412.6980) (2014)

This paper introduces the Adam optimizer, a variant of SGD that computes estimates of the first and second moments of the gradients. From what I know, its been unchallenged for over a decade. I implemented this one myself, and wasn't able to get my VAE to learn anything without it. 

- [Decoupled Weight Decay Regularization](https://arxiv.org/abs/1711.05101) (2017) *TO READ*

- ✔️ [Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift](https://arxiv.org/abs/1502.03167) (2015)

This paper introduces a technique to remedy a problem in training deep neural networks called internal covariance shift, which is the distribution of each layer's input changes during training. This technique, called batch normalization, normalizes each element of each layer activation using estimates of the mean and variances computed over the minibatch. It then adds two learnable parameters to linearly scale each normalized activation. This is another favorite paper of mine. I love how dramatic the improvement is for how simple the solution is. A paper that makes you go: why didn't I think of that?

- ✔️ [Layer Normalization](https://arxiv.org/abs/1607.06450) (2016)

This paper is a followup to the Batch Normalization paper. Batch normalization, though effective, does slow down for large batch sizes. Layer normalization instead normalizes each element of each layer activation using the same estimate of the mean and variance over the hidden layers of the network, but has different normalization across the batch. This allows for normalization with a batch size of one.

- ✔️ [Root Mean Square Layer Normalization](https://arxiv.org/abs/1910.07467) (2019)

The third (and final?) well-known layer-wise normalization trick, and the one that is currently in use for most open source LLMs, replacing the original Layer Norm suggestions from *Attention is All you Need*.

- [Quantization-Aware Distillation for NVFP4 Inference Accuracy Recovery](https://research.nvidia.com/labs/nemotron/files/NVFP4-QAD-Report.pdf) (2026) *TO READ*

- [Dropout: A Simple Way to Prevent Neural Networks from Overfitting](https://www.cs.toronto.edu/~rsalakhu/papers/srivastava14a.pdf) (2014) *TO READ*

- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) (2021) *TO READ*

---

## Improvements to the Classics

This section contains various improvements to classic architectures.

- ✔️ [Decision Transformer: Reinforcement Learning via Sequence Modeling](https://arxiv.org/abs/2106.01345) (2021) 

This paper describes modeling the offline reinforcement learning framework as a sequence modeling task, and shows that transformers are good at it too. In fact, they get comparable results to pure RL algorithms. 

- ✔️ [mHC: Manifold-Constrained Hyper-Connections](https://arxiv.org/abs/2512.24880) (2026) 

I had no idea researchers were considering changing the residual connection, I thought that was sacred! I guess that's what makes a researcher. This paper was very interesting, though likely only useful for cutting edge labs. To be clear, I will be stealing their hyperparams for my own language model soon enough.

- ✔️ [Neural Discrete Representation Learning](https://arxiv.org/abs/1711.00937) (2017)

Apparently VQ-VAEs are popular in pure RL work like [Dreamerv3](https://arxiv.org/abs/2301.04104). It is interesting to me that a discrete subset of continuous latent representations works as well as a purely continuous latent space. I wonder where this thread of research has gone since this paper...

- [On the Relationship between Self-Attention and Convolutional Layers](https://arxiv.org/abs/1911.03584) (2019) *TO READ*

- [Multi-Game Decision Transformers](https://arxiv.org/abs/2205.15241) (2022) *TO READ*

- [Hierarchical Reasoning Model](https://arxiv.org/abs/2506.21734) (2025) *TO READ*

- [Less is More: Recursive Reasoning with Tiny Networks](https://arxiv.org/abs/2510.04871) (2025) *TO READ*

- [Next-Latent Prediction Transformers Learn Compact World Models](https://arxiv.org/abs/2511.05963) (2025) *TO READ*

---

## Vision

Oops all Transformers.

- ✔️ [UniverSeg: Universal Medical Image Segmentation](https://arxiv.org/abs/2304.06131) (2023)

I tried to get this to work for essentially months, to no avail.

- [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) (2020) *TO READ*

- [Rethinking and Improving Relative Position Encoding for Vision Transformer](https://arxiv.org/abs/2107.14222) (2021) *TO READ*

- [DeepNet: Scaling Transformers to 1,000 Layers](https://arxiv.org/abs/2203.00555) (2022) *TO READ*

---

## Image Generation

Image generation is just the coolest. Computers can draw!

- [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) (2021) *TO READ*

- [Denoising Diffusion Implicit Models](https://arxiv.org/abs/2010.02502) (2020) *TO READ*

- [Classifier-Free Diffusion Guidance](https://arxiv.org/abs/2207.12598) (2022) *TO READ*

- [Score-Based Generative Modeling through Stochastic Differential Equations](https://arxiv.org/abs/2011.13456) (2021) *TO READ*

- [Hierarchical Text-Conditional Image Generation with CLIP Latents](https://cdn.openai.com/papers/dall-e-2.pdf) (2022) *TO READ*

- [Scalable Diffusion Models with Transformers](https://arxiv.org/abs/2212.09748) (2023) *TO READ*

- [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) (2023) *TO READ*

---

## Specific Models

Sometimes you just gotta read about a cool model.

- ✔️ [Gemma: Open Models Based on Gemini Research and Technology](https://arxiv.org/abs/2403.08295)
- ✔️ [Gemma 2: Improving Open Language Models at a Practical Size](https://arxiv.org/abs/2408.00118)
- ✔️ [Gemma 3 Technical Report](https://arxiv.org/abs/2503.19786)

The Gemma series of models are a great place to learn about current architectures and practices for LLMs.

- ✔️ [DINOv3](https://arxiv.org/abs/2508.10104) (2025)

I have done a lot of work with DINOv3. I am nothing but impressed with its capabilities, and FAIR's dedication to open source intelligence. They deserve a massive shoutout for their work, effort, communication, and so on. Also the distillations alone? Come on.

---

## Alternative Architectures

Neural networks are amazing, but there are countless other architectures out there. Can anything do better?

- ✔️ [Deep Differentiable Logic Gate Networks](https://arxiv.org/abs/2210.08277) (2022)
- ✔️ [Convolutional Differentiable Logic Gate Networks](https://arxiv.org/abs/2411.04732) (2024)

This pair of papers introduces networks where instead of learning floating point parameters, they learn the choice of a specific logic gate. Training these networks is slower, but the inference speed is insanely fast. Even better, one can print a tiny ASIC with the learned network to get inference blazingly fast.

- [Deep Stochastic Logic Gate Networks](https://ieeexplore.ieee.org/abstract/document/10301592) (2024) *TO READ*

---

## AI Safety

The future is in our (really just ~500 people that aren't me) hands.

- ✔️ [The Superintelligent Will: Motivation and Instrumental Rationality in Advanced Artificial Agents](https://link.springer.com/article/10.1007/s11023-012-9281-3) (2012)

This essay introduces a series of fundamental concepts in AI safety, namely instrumental convergence. Instrumental convergence is the idea that any significantly capable agent with almost any terminal goal would necessarily create certain sub-goals in its pursuit. These instrumental sub-goals include access to resources and self preservation. I never know how useful old AI Safety work is because of the transition away from RL-based systems, but it is a useful idea. I even wrote a blog post about it!

- ✔️ [The Pain Axis: LLMs Represent Self-Directed Harm and Act to Relieve It](https://arxiv.org/abs/2609.16247v1) (2026)

This study identifies a concept vector in LLMs for pain to the model itself. They show that this pain is closest to human cognitive pain, such as frusteration and worthlessness, as opposed to bodily pain. Furthermore, when increasing this pain signal, the models studied could identify when the signal was applied compared to when it was not, and similarly acted to reduce the pain in experiments where the model can press a button to stop it. The AI welfare question is fast approaching. I hope that these programs don't have to suffer like we do.

- [From AGI to ASI](https://arxiv.org/abs/2606.12683v1) (2026) *TO READ*

- [AI 2027](https://ai-2027.com/) (2025) *TO READ*

- [SITUATIONAL AWARENESS: The Decade Ahead](https://situational-awareness.ai/) (2024) *TO READ*

---

## Biology and Evolution

Neural networks are loosely (loosely) based on the brain. What about algorithms that are more closely linked with brain function?

- ✔️ [A Brain-like Synergistic Core in LLMs Drives Behaviour and Learning](https://arxiv.org/abs/2601.06851) (2026)

An information-theoretic approach to understanding which components of an LLM are active for high-level general reasoning, like in math. It finds that the most synergistic components of an LLM (among attention heads) are in the middle of the network, where the beginning and ends do the housekeeping of basic feature recognition and de/tokenization. This is closely related to [David Ng's model surgery blog post](https://dnhkng.github.io/posts/rys/). Also David and I use the same website template!

- [A Survey on Brain-Inspired Deep Learning via Predictive Coding](https://arxiv.org/abs/2308.07870) (2025) *TO READ*

- [Continuous Thought Machines](https://arxiv.org/abs/2505.05522) (2025) *TO READ*

---

## Interpretability

Wait what is the program I made doing?

- ✔️ [In-context Learning and Induction Heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html) (2022)

In-context learning is the most important emergent phenomena in AI I know of. Discovering its internal mechanisms in extremely thorough detail is facinating and critical. I also like their definition of in-context learning simply as a significant decrease in loss at a later token in the context compared to an earlier one (the 50-th token compared to the 500-th token in the post). One of my favorite graphs in this post is the drop in this "score" during training.

- ✔️ [Out-of-distribution generalization via composition: a lens through induction heads in Transformers](https://arxiv.org/abs/2408.09503) (2024)

A follow up to the above paper. It goes into more of the same, showing the rapid generalization attention only models exhibit on toy in-context learning tasks. They provide a description of what the transformer figures out how to do in this rapid generalization period.

- [Stochastic Neighbor Embedding](https://proceedings.neurips.cc/paper_files/paper/2002/file/6150ccc6069bea6b5716254057a194ef-Paper.pdf) (2002) *TO READ*

- [A Survey on Sparse Autoencoders: Interpreting the Internal Mechanisms of Large Language Models](https://arxiv.org/abs/2503.05613) (2025) *TO READ*

- [On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) *TO READ*

---

## Blog Posts

So much of what there is to learn about modern AI is in blogs.

- ✔️ [Leela Chess Zero Blog](https://lczero.org/blog/2024/02/transformer-progress/)

It's really cool to see how far the OSS community has pushed AlphaZero strategies in chess. I also *love* the chess attention maps so much that I decided to go back to working on my 2048 bot.

- ✔️ [LLM Neuroanatomy: How I Topped the LLM Leaderboard Without Changing a Single Weigh](https://dnhkng.github.io/posts/rys/)

David Ng finds that you can just find chunks of layers in the middle of a large LLM, copy them, and improve performance. A great example of ``this shouldn't work" turning into ``why does this work". David's writing style also makes it a fast and entertaining read.

- ✔️ [My Calculator is a Transformer](https://sinclairs.gitlab.io/blog/my-calculator-is-a-transformer/)

Stephen Sinclair makes a functional calculator entirely within the weights of a transformer. I bet this was a great project in understanding how information flows through each component in the architecture. Really inspired by this post.


## Other resources

Research papers are great, but there are many ways to get information on the concepts and pace of the field. 

- ✔️ [Transformer Math 101](https://blog.eleuther.ai/transformer-math/)

This blog post is great for planning your next decoder-only transformer!

- ✔️ [Spinning Up on Deep RL](https://spinningup.openai.com/en/latest/)

This blog post is great for getting a quick understanding of algorithms like PO and PPO.

- ✔️ [Even Superhuman Go AIs Have Surprising Failure Modes](https://www.alignmentforum.org/posts/DCL3MmMiPsuMxP45a/even-superhuman-go-ais-have-surprising-failure-modes) (2023)

This must be a CNN thing. Insert the image of the dog in the shadow of a fence being identified as a tiger.

- ✔️ [Leiden Declaration on Artificial Intelligence and Mathematics](https://leidendeclaration.ai/)

It is a strange world we live in. I hope we don't lose our love for discovery as these things continue to improve.

- [Epoch AI](https://epoch.ai/), especially their graph work like [this post](https://epoch.ai/data-insights/compute-trend-post-2010)

- [Working with AI: Measuring the Applicability of Generative AI to Occupations](https://arxiv.org/abs/2507.07935)




