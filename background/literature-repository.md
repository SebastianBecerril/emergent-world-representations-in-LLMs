### **[K. Li, A. K. Hopkins, D. Bau, F. Viégas, H. Pfister, and M. Wattenberg, “Emergent world representations: Exploring a sequence model trained on a synthetic task,” in Proc. Int. Conf. on Learning Representations (ICLR), 2023.](https://arxiv.org/abs/2210.13382)**

This paper focuses on training a GPT-like language model to play the game of Othello, a game of less complexity than chess that can still be used to ask the question of whether language models have internal world or state representations. There were a couple of relevant and interesting points for our research. First, it was discovered that linear probes did not perform nearly as well as nonlinear probes (2-layer MLPs), which shows that different probing techniques must be tested in order to get a more complete picture. Another was the use of the probe to modify activations such that the internal board representation was changed, which led to new predictions being made as opposed to the original ones. Finally, the creation of latent saliency maps was also an interesting result that allows us to better visualize how the model predicts the next move based on the representation.  
A relevant tool in this paper was the model that they used which was an 8-layer GPT model (Radford et al., 2018; 2019; Brown et al., 2020) with an 8-head attention mechanism and a 512-dimensional hidden space.

---

### **[E. Hernandez, B. Z. Li, and J. Andreas, “Inspecting and editing knowledge representations in language models,” in Proc. Conf. on Language Modeling (COLM), 2024.](https://arxiv.org/abs/2304.00740)**

This paper discusses the use of a tool called REMEDI, a method to not only inspect a language model’s internal representation of different subjects but also modify them in a non-conflicting manner. REMEDI is mainly discussed to be used to edit an entity’s representation at a single token and layer, thus changing the behavior of the model without changing the weights or parameters themselves. What is relevant for our purpose would be to use this research not initially to edit any representations, but to probe in order to visualize and understand the internal representation of our model.  
They provide their Python library and it is publicly available, so this could potentially be used as an out-of-the-box first attempt for trying to probe our model.

---

### **[C. Jin and M. Rinard, “Emergent representations of program semantics in language models trained on programs,” in Proc. 41st Int. Conf. on Machine Learning (ICML), vol. 235, PMLR, 2024.](https://arxiv.org/abs/2305.11169)**

The focus of this paper is to research the presence of emergent intermediate program representations and semantics, even when such information is not included in the training data. The paper outlines different probing techniques in order to obtain an abstract representation of the intermediate states (choosing to only retain key details), such as linear probes and 1- and 2-layer MLPs. An interesting point made by the paper is whether the probe is actually learning the semantics of the representation or if it's just learning the syntax and token encodings of the task. Through changing the mapping of different actions in the training data, it is determined that the probe is indeed probing for the semantics.  
Most relevant tool by this paper that can be used as a first step in our work is the model that they use—a 350M parameter variant of the CodeGen architecture (Nijkamp et al., 2023) in the HuggingFace Transformers library (Wolf et al., 2020), trained from initialization for approximately 2.5 billion tokens.

---

### **[Y. Chen et al., “Designing a dashboard for transparency and control of conversational AI,” arXiv preprint arXiv:2406.07882, 2024.](https://arxiv.org/pdf/2406.07882)**

This paper focuses on researching whether large language models contain internal “user models” and how these internal representations can be surfaced and manipulated in real time. The authors train linear probes using the model LLaMa2-Chat-13B to determine various user characteristics (such as age, gender, education level, and socioeconomic status) from the model’s activations. Another focus is constructing “control probes” that can intervene on these representations to change the model’s behavior. A particularly interesting point is that the probes can be used not only for inspection but also for modifying activations, showing how different inferred attributes lead to different responses from the model. The real-time intervention on editing the model’s internal representation of the user can be of particular interest for our project.
