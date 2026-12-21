## Jeet Shah

I study how machines weigh sight, sound and language to understand the world, and what goes wrong when those senses disagree.

Master of Computer Science student at the University of Sydney. Before that, two and a half years at Aptiv building in-car speech and vision models that ran in under 100 ms.

### Latest: when do the face and the voice share information?

<a href="https://github.com/mrdetective007/face-voice-information-flow"><img src="assets/itso-lag.png" width="600" alt="Mutual information between facial motion and voice across time lags, 24 actors. It peaks when the face leads the voice by about 100 ms."></a>

In emotional speech (RAVDESS, 24 actors), the information shared by face and voice peaks when the face leads by about 100 ms, in 24 of 24 actors. That the face moves first was already known. What is new is the method and one finding: a lag-resolved mutual-information estimator that I checked on simulations before trusting it (a naive shuffle test gave false positives every time, circular-shift surrogates 6% of the time), and the result that, at the peak, about 78% of the shared information belongs to the individual take, not the script. Pre-registered, with every deviation logged. [Code and pre-registration](https://github.com/mrdetective007/face-voice-information-flow)

[mrdetective007.github.io](https://mrdetective007.github.io) · [LinkedIn](https://www.linkedin.com/in/jeetashah) · [X](https://x.com/_jashah_) · jeetashah25@gmail.com
