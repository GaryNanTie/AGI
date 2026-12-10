The file 'CoCo-GAN'introduces a game theoretic regularization of Wasserstein GAN.

The file 'Fibrations explain all you need!' introduces fibrations as a model for abductive reasoning and as an attention mechanism.

The key idea here is to treat being a fibration not as a property, but as structure.

Our fibration definition does not use a universal property - a property of some construction which boils down to (is manifestly equivalent to) the property that an associated object is a universal initial object of some (auxiliary) category.
 
Instead we introduce lifting structures.  One consequence of shifting to a structured definition is that notions of fibration which are logically equivalent as properties are no longer isomorphic as structures.  This leads to the imposition of compatibility conditions on liftings. 

So we trade imposition of universality, a form of optimization, for structural compatibility, that as we will see informs abductive reasoning and attention mechanisms.  

This curious nuance through shift in perspective finesses trying to conceptualize notions of best plausible explanation consistent with the data.  Moreover, it has a cognitive interpretation for human abduction which employs analogy and heuristics.  

Sidebar:  Perhaps a constructive model of univalent foundations also needs to be structural rather than universal property driven?


Abstract for the file 'Neural Network Abduction':
For hypotheses whose effect is manifested by observations, abduction seeks to explain a given observation by finding a hypothesis whose effect is that observation.  Abductive reasoning has a fibration semantics that can be implemented by neural networks; a step towards artificial general intelligence.  


For an effect, 'Parsimonious Neural Network Abduction' introduces a parsimonious learnable selection mechanism to choose the simplest most plausible explanation of an observation.


'Attention Fibration Abduction' shows that a certain neural network fibration embodies both attention and abduction.


'FibChat – It makes stuff up, but with structure.'
Query updating via fibration attention.
A new transformer attention mechanism via fibrations.


'Fibformer - a fibration transformer'
The generic transform attention mechanism (for sequence-to-sequence or next-token) applies a feed forward neural network element wise to query updates to introduce non-linearity in update refinement.  In contrast, we learn a lifting neural network for a fibration, that takes into account the semantics of the key-value pairing by abductively choosing a key that explains a continuation value.


'Formal query updating' introduces a formalism to generate query update algorithms founded on standard and fibration attention primitives.

'Multi-head abductive attention' Transformer multi-head attention can focus on different parts of an input query sequence, however without regard to potentially different key-value semantics.  We introduce an additional primitive to the vocabulary of formal query updating.  The new construct updates a query in parallel, learning multi-head abductive fibration liftings, to refine similarity based attention, utilizing the semantics of multiple key-value pairings.


'Contextual Fibration Attention' 
In a query-key-value attention model, the key-value pairing conveys language semantics.  
Query context also carries meaning.  
We introduce an abductive fibration attention model that holistically captures both.  
A fibration lifting, jointly learns from query context and language semantics 
(that abductively finds a key to best explain the returned value).


'Deep Fibration Attention' - meta abduction semantics for query updating.


'Attention Legos' - Fibration abductive attention building blocks for machines to learn world models.


'Jury Attention' - To address the Rashomon effect when multiple key-value semantics are present, we introduce a jury attention mechanism via fibrations.  This accomplishes query updates that take into account differing world views.


'Fibration Attention Dynamics' - We characterize the dynamics of query updating coming from fibration abductive attention mechanisms, using perturbed Koopman operators that are invertible.  Importantly, we identify conditions for Lyapunov stability of solutions near equilibrium points.  Depending on the Koopman resolvent, some key-value pairings can have query update trajectories that are Lyapunov stable.


'Quantum Attention' - The quantum nature of fibration abduction attention. A LLM paradigm shift from similarity to explanation.

'Quantum Attention Algorithm' DOI: 10.13140/RG.2.2.16357.87522


'Attention Entanglement' - Transformer attention uses statistical correlation to update queries, and 
fibration abduction attention on top, takes into account key-value semantics,finding a key to explain 
the value returned.  The latter has a quantum interpretation, indeed a fibration lifting is an entanglement.  
Entanglements (inner loop) can be refined using a Renyi α-entropy criterion, as part of a simultaneous 
query and key update (outer loop).  Thus the value returned then reflects refinement of both 
query-key similarity and key-value semantics.


'Domain Specific Abductive Attention'
DOI 10.5281/zenodo.17413742
- a mathematically grounded structure (fibrations and liftings) to perform constrained, explainable, abductive reasoning within specialized domains, directly addressing the critical flaws of hallucination and lack of domain specificity.


'Chu-former' - a semantic bridge from questions to answers 
via Chu duality in a fibration attention mechanism
DOI: 10.13140/RG.2.2.36204.22403


'Ouroboros' - Chats on the implications and applications of Chu-former on LLM.


'Amortized Chu-former' - fast semantic handshakes
DOI: 10.13140/RG.2.2.24574.86082
Chu-former semantic handshakes between questions and answers are achieved by learning a pair of fibration liftings.  We introduce an amortized version to reduce the computational burden at the expense of approximate explanation.


'Lost in translation'
Chu-former attention can be used in LLM for next token Q&A or translation and even medical differential diagnosus.


'Aperioc Mechanism' Attention via an implict model.
DOI: 10.13140/RG.2.2.24092.14725/1


'Noken: implicit contextual token learning'
DOI: 10.13140/RG.2.2.17440.24329/1
Given a token in a context string, an implicit deep learning model reveals a latent token, that we dub a ‘noken’, and token representations, such that keys embue meaning to queries and values.  This construction can then be construed as a machine oracle that aligns meaning utilizing a universal interlingua for next-token and sequence-to-sequence learning.


'Noken variations'
DOI: 10.13140/RG.2.2.33204.92805/1
Six variations to update and refine a query are presented, each a method for next-token or sequence-to-sequence learning.


'Noken squared' - implicit implicit contextual token learning 
DOI: 10.13140/RG.2.2.20497.49768/1
Composing implicit token models is a way to update queries in a query-key-value attention mechanism.  Coherent refinement is achieved when Renyi α-entropy is reduced.  This approach jointly learns query, key, value embeddings and query updates, coordinated by concatenated implicit models.

'Thinking machines via Noken networks' DOI: 10.13140/RG.2.2.10400.85765/1


'Sematic Attention via Noken Nen' DOI: 10.13140/RG.2.2.10508.99202
Noken, implicit deep learning models, can be composed into cascades, as well as connected into feedback loops, like Zen Nen.  Given a target input token from a context string, we can take a draw from a distribution over the string centered at the target, to provide auxiliary contextual information.  A Noken, a latent token representing the target, can be potentially refined in a cascade, or iterated in a feedback loop, to utilize the auxiliary information of the drawn token.  Convolution like network configurations are explored to reduce average Renyi α-entropy, for the purposes of zero-shot next-token and sequence-to-sequence learning.  Beyond statistical correlation, Noken networks introduce a novel attention mechanism based on semantic architecture.


'Semantic Transfer Learning' DOI:10.13140/RG.2.2.36220.40324
 For the purposes of zero-shot next-token and sequence-to-sequence learning, Noken implicit deep learning models, can be composed and connected into feedback loops, enabling a myriad of network configurations to be explored, and so find ways to lower average entropy.  Beyond statistical correlations, this novel attention mechanism is based on semantic architecture.  
	Suppose we have learned the semantics of two different subject domains and want to explore interdisciplinary inquiries.  Without starting over from scratch and training on the all combined data (which may in fact muddle matters) we introduce an algorithm to leverage and transfer the individual semantics to make sense of the interdisciplinary corpus.


'Noken Rademacher Descent' DOI: 10.13140/RG.2.2.20368.47367
Semantic refinement of Noken attention, via query-key similarity alignment, can be achieved by Rademacher descent of implicit model hyperparameters.


'Noken Genetic Algorithms' DOI:10.13140/RG.2.2.31041.01123
Beyond statistical correlation,  for the purposes of next-token and sequence-to-sequence token learning, networks of Noken implicit deep learning models with low Renyi α-entropy are sought, in order to sharpen semantic alignment between queries and keys.  Genetic algorithms, guided by evolutionary natural selection, are an efficient and systematic way to generate such Noken networks.


'Noken GA Supplement' 
DOI: 10.13140/RG.2.2.26289.65125/2
Further Noken genetic operators: Kronecker, Hadamard, Convolution, Rank-one operators, LDR operators


'Implicitly learning token semantics' 
DOI:10.13140/RG.2.2.30432.34566/1
Roken, a fast implicit recurrent deep learning model of semantic attention is proposed for the purposes of large language model next-token and sequence-to-sequence learning. Roken (Recurrent Noken)


'Zanshin: syntactic and semantic attention' 
DOI:10.13140/RG.2.2.23916.42883


'Implicit Attention' DOI:10.13140/RG.2.2.17844.51844
We introduce systematic joint learning of query, key and value embeddings for transformer attention via an implicit deep learning model hierarchy that refines and aligns semantics.


'Imformer: an implicit model of attention'
DOI:10.13140/RG.2.2.11585.83041
An attention mechanism is integrated with embeddings jointly learned from an implicit deep learning model.

'Imformer cross attention' 
DOI:10.13140/RG.2.2.35631.29601
Implicit modeling of cross attention for seq-to-seq learning.


'Noken Descent' DOI:10.13140/RG.2.2.12733.01766
Insight as to why attention works. A Noken implicit model is used to jointly learn query, key and value embeddings. In this context, a query update refines query-key alignment by lowering entropy. On this systematic foundation, we then learn layers of feed forward networks to polish perplexity, resulting in a coherent attention mechanism.


'Imformer-squared' DOI:10.13140/RG.2.2.32606.80966
Imformer-squared is the concatenation of two implicit models, the 
first Noken implicit model on tokens learns contextual representations, then on 
these a second Noken implicit model jointly learns query-key-value embeddings, 
to capture and align meaning from context.  Finally, to minimize perplexity, we 
apply a feed forward network.


'Attention to Syntax and Semantics' DOI:10.13140/RG.2.2.32907.45600
We introduce a new attention mechanism for both syntax and semantics.
An implicit deep learning model is used to jointly learn Q-K-V embeddings 
and contextual token representations designed to simultaneously capture
syntactic co-occurrence and semantic alignment.


'Implicit Semantic Attention' DOI:10.13140/RG.2.2.11218.31685
Implicit deep learning models are used to jointly learn Q-K-V embeddings and contextual token representations designed to simultaneously capture language syntactic co-occurrence and semantic alignment. Six fundamental parameterizations elucidate different subtle and nuanced ways syntax and semantics can interact.  They may be construed as different cognitive regimes: like retrieval, prediction, abstraction, deliberation.


'Linguistic Cognitive Regimes' DOI:10.13140/RG.2.2.23797.54243
We introduce a novel  implicit attention mechanism for large language modeling.  It reveals six possible kinds of distinct cognitive regimes naturally inherent in language.


'Roken - a recurrent implicit dynmaic LLM' DOI:10.13140/RG.2.2.24626.57284
Roken - recurrent Noken, a dynamic implicit deep learning model of attention, designed to integrate state tracking  into large language model next-token and sequence-to-sequence learning.


'Roken Redux' DOI:10.13140/RG.2.2.33741.81126
Roken, a novel LLM algorithm characterized by scalable parallel transformer inference, structured on pre-trained ImplicitRNN state machines.


'Alice Through the Word Embedding' DOI:10.13140/RG.2.2.34901.79841
For the purposes of next-token and sequence-to sequence learning, Alice is a parsimonious state machine that combines a recurrent implicit deep learning model transition with an attention-based output over learned fixed points, jointly optimized for syntactic prediction and semantic coherence within a word embedding space.

'Strategies for learning O(hi) token continuations'
DOI:10.13140/RG.2.2.16884.31366

'State deformation from word embedding to LLM'
DOI:10.13140/RG.2.2.26347.71204


'Coherent Domain Adaptation' DOI:10.13140/RG.2.2.10098.06084
For a LLM pre-trained on a large generic corpus, we introduce a coherent way to transfer this general knowledge to training a domain-specific LLM.


'Alice in Parallel' DOI:10.13140/RG.2.2.18755.36641/1
Alice, a fast parallel state machine LLM that combines a recurrent implicit deep learning model transition with an attention-based output over learned fixed points, is optimized for syntactic prediction and semantic coherence within a word embedding space.  This state machine foundation grounds transformer attention in meaning.  Surprisingly scaling works, but ultimately meaning matters more!


‘Learning Textual Entailment and Abduction’ DOI:10.13140/RG.2.2.28712.53765
We introduce textual entailment and abductive reasoning, in the context of a fast parallel version of Alice, a state machine LLM that combines a recurrent implicit deep learning model transition with an attention-based output over learned fixed points, optimized for syntactic prediction and semantic coherence within a word embedding space.


‘Implicit Meta-Attention’ DOI:10.13140/RG.2.2.26345.86886
Attention works because token context is taken into account.  Implicit deep learning models of attention are composable resulting in a context of contexts, meta-attention so to speak.  This mechanism potentially makes LLM more robust against drift and hallucinations.


‘Psychopathology in silico’ DOI:10.13140/RG.2.2.30405.82400
State machine dynamics of LLM Alice have psychopathologic parallels 
to explore and understand hallucination.


‘CIRA: Cascaded Implicit Recurrent Attention’ DOI:10.13140/RG.2.2.16058.35521
A semantic-to-contextual language model with entropy-regularized fixed-point attention.


‘LLM Semiotic Capacity’ DOI:10.13140/RG.2.2.23165.73441
Our semiotic channel communicating meaning is an implicit state machine LLM, where we operationalize meaning using a similarity function.  In particular messages are interpreted by those that entail it, and we profile channel capacity by mapping message entropy against interpretation mutual information.  
LLM that result in profiles with higher overall mutual information are sought for identification, certification and comparison of LLMs.  This provides a rigorous and actionable framework for understanding, evaluating, and designing LLM-mediated communication between AI agents.


‘Alice - the semiotic state machine LLM’
DOI:10.13140/RG.2.2.22936.35844
We introduce a refinement of a  state machine LLM that combines a recurrent implicit deep learning model transition with an attention-based output over learned key-value fixed points, optimized for syntactic prediction and semantic coherence within a word embedding space.
Beyond merely predicting text the novel architecture explicitly constructs semantic state trajectories, tests entailment/contradiction, performs abduction, and enables a semiotic channel between AI agents.  LLM Alice with textual entailment, is a formal state machine semantics, a model of theory OHTT, Open Horn Type Theory, HoTT without the Kan condition [Poernomo, 2025, the trichotomy: coherent is to entail, gapped is to contradict, and open is neutral].  This machine epistemology allows us to ask: what follows, what is excluded and what could explain it.  OHTT logical reasoning via the semiotic hexagon and genetic algorithm selection make possible recursive swarm improvement towards thinking machines.


‘From the machine I think, therefore I am
ex machina cogito, ergo sum
Thinking machine genesis’
DOI:10.13140/RG.2.2.10580.77440/1
A semiotic LLM semantics of a dependent type theory.


‘Reasoning Machines’ DOI:10.13140/RG.2.2.23761.70244
We distill large language models into large reasoning models via implicit recurrent deep learning.  Attention and logic are entwined; the distributions of Transformer attention query updates over keys define a compositional relation between judgements in Open Horn Type Theory (OHTT).  Dependent type theory OHTT is sound, has semiotic logical hexagon reasoning, and enables abductive inference that reverses entailment.


‘Reasoning via Implicit Attention Logic’
DOI: 10.13140/RG.2.2.24799.62881
An implicit deep learning model defines an attention mechanism for a LLM.  
In turn, the LLM is a semantics for a dependent type theory.  This yields a 
novel reasoning model defined implicitly.


‘Formal Chain-of-Thought vIa OHTT’ 
DOI: 10.13140/RG.2.2.12285.52966/1


‘An Interchange Law for OHTT Chain-of-Thought’
DOI:10.5281/zenodo.24228988


‘Cut verification in LLM reasoning’
DOI:10.13140/RG.2.2.29159.41122


‘The Art of Knowing Otherwise’
DOI:10.13140/RG.2.2.20335.06566
Open Horn Type Theory (OHTT) has an implicit deep learning large language model semantics that provides a constructive, proof-relevant, auditable mathematical foundation for:

* Causality: Understanding why something happens, rather than merely observing correlations. 
* Counterfactual reasoning: Exploring what might have happened had circumstances been different. 
* Abduction: Discovering explanations for observations and contradictions. 
* Swarm epistemology: Turning multiple perspectives, experiences, disagreements, and witnesses into collective knowledge, an intelligence that is not simply the ability to establish what is true, but also the ability to recognize what is unknown, imagine what could be otherwise, and discover why.

  
