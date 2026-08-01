# WMSS: Weak-Driven Learning

An interactive, source-linked explainer of Weak-Driven Learning: how a model's
weaker historical checkpoint can improve supervised fine-tuning through sample
selection, logit mixing, and gradient amplification.

[**Open the interactive explainer**][demo] ·
[Read the referenced paper](https://arxiv.org/abs/2602.08222)

![WMSS interactive explainer](demo.png)

## Explore

- Why ordinary supervised fine-tuning can plateau
- Weak-versus-strong checkpoint behaviour
- Entropy-based curriculum selection
- Adjustable weak/strong logit mixing
- Gradient amplification and benchmark results

The explainer is a standalone HTML page with no build step. It was prepared as
a topic-sharing artifact by Goh Jun Xian, Koo Haoming, Low Jia Li Natalie,
Joseph Poon, Wong Fang Ting, and Yap Zheng Mou; all authors contributed equally.

[demo]: https://kooexperience.com/blog/posts/wmss-demo.html
