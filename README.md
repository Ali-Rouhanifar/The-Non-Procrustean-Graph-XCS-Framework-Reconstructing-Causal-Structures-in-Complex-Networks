The Non-Procrustean Graph-XCS Framework: Reconstructing Causal Structures in Complex Socio-Digital Networks

Abstract

Current computational models of digital social dynamics often fall into the "Procrustean Trap"—a tendency to force heterogeneous, non-linear, and topologically complex human behaviors into rigid, homogenized statistical frameworks. Such "flattening" of data leads to the loss of critical structural nuances and fails to distinguish between mere correlation and true causality in digital media's impact on democratic processes. This paper proposes a novel paradigm: The Non-Procrustean Graph-XCS Framework. By synthesizing Graph Contrastive Learning (GCL) with Learning Classifier Systems (XCS), we propose a dual-layered architecture. The GCL layer captures the multi-scale topological signatures of the network, while the XCS layer derives interpretable, rule-based causal representations. Unlike black-box neural architectures that aggregate variance, our framework preserves the structural idiosyncrasies of individual nodes within their local graph contexts. We demonstrate, through the lens of digital media's effect on political polarization, how this framework successfully reconstructs causal pathways that traditional correlational models overlook, providing a robust tool for analyzing the systemic risks to global democracy.

1. Introduction

The digital transformation of the public sphere has fundamentally altered the mechanics of democratic engagement. As social interactions migrate to algorithmic platforms, the complexity of information flow, echo chamber formation, and political polarization has escalated beyond the reach of classical sociological models. A central challenge in contemporary computational social science is the "Causality-Correlation Gap": the inability to discern whether digital media consumption actively shapes democratic values or whether existing social stratifications are merely amplified by algorithmic feedback loops.

Historically, the attempt to model these phenomena has been marred by what we term "Procrustean Modeling." In the classical statistical tradition, data points are often subjected to aggressive normalization or reductionist transformations to fit predefined linear or isotropic structures. Just as the mythological Procrustes adjusted the length of his guests to fit his bed by either stretching or amputating, contemporary models often "amputate" the topological context of a user or "stretch" local variances to fit global averages. This homogenization erases the very structural signals—such as community modularity, node centrality, and bridge-based information diffusion—that drive causal shifts in democratic stability.

To move beyond this limitation, we argue that a paradigm shift is required: from homogenizing models to context-aware, rule-based architectures. We propose the Non-Procrustean Graph-XCS Framework, a hybrid intelligence system designed to respect the inherent heterogeneity of complex networks. This framework rests on two synergistic pillars:

First, we leverage Graph Learning, specifically through the lens of Contrastive Learning. Instead of treating users as isolated vectors, we represent them through their structural embeddings. This ensures that the "shape" of the network—the clusters, the voids, and the bridges—is preserved as a fundamental feature of the data, rather than being smoothed away.

Second, we integrate Learning Classifier Systems (XCS). While deep learning excels at pattern recognition, it remains notoriously opaque regarding the logic of its decisions. XCS, a form of evolutionary reinforcement learning, operates through the derivation of explicit, interpretable rules. By embedding XCS within a graph-centric environment, we enable the system to learn rules that are not merely feature-dependent, but topology-dependent. For example, rather than a rule stating "High frequency of political posts leads to polarization," our framework can derive: "If a node resides in a high-modularity cluster with low bridge-connectivity, then polarized content consumption is causally linked to information siloing."

The contribution of this paper is three-fold:

1. We introduce a formal mathematical bridge between topological graph representations and rule-based reinforcement learning.

2. We provide a theoretical defense against the "Procrustean Bias" in social media analytics, demonstrating how structural preservation enhances causal inference.

3. We apply this framework to the critical domain of digital media and democracy, providing a systematic approach to identifying the causal drivers of democratic erosion in complex socio-technical systems.
 
Through this synthesis, we move toward a machine intelligence that does not seek to make the world uniform, but rather seeks to understand the profound implications of its inherent diversity.
