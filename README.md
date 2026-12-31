## Jeet Shah

I study how machines weigh sight, sound and language to understand the world, and what goes wrong when those senses disagree.

Master of Computer Science student at the University of Sydney. Before that, two and a half years at Aptiv building in-car speech and vision models that ran in under 100 ms.

### Latest: when do the face and the voice share information?

<a href="https://github.com/mrdetective007/face-voice-information-flow"><img src="assets/itso-lag.png" width="600" alt="Mutual information between facial motion and voice across time lags, 24 actors. It peaks when the face leads the voice by about 100 ms."></a>

In emotional speech (RAVDESS, 24 actors), face and voice share the most information when the face is about 100 ms ahead. The coupling is above chance in all 24 actors, and the peak is face-first in 22 of them. About 78% of it belongs to the individual take, not the script.

A visual lead was already known. What is new is the estimator, resolved over time lags and checked on simulations first: a naive shuffle test gave false positives in 80 of 80 runs, circular-shift surrogates in 5 of 80. The analysis plan was fixed in advance and every deviation is logged. [Code and plan](https://github.com/mrdetective007/face-voice-information-flow) · [Explainer](https://mrdetective007.github.io/blog/face-or-voice/)

[mrdetective007.github.io](https://mrdetective007.github.io) · [LinkedIn](https://www.linkedin.com/in/jeetashah) · [X](https://x.com/_jashah_) · jeetashah25@gmail.com
