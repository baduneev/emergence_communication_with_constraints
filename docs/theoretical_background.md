# Theoretical Background & Literature Review

---

## 🧠 Core Concepts

### Information Entropy

When agents send messages, the **entropy** of their communication measures information content:

$$H = -\sum_i p(x_i) \log p(x_i)$$

- **High entropy (H ≈ 2.8 bits)**: Each symbol equally likely → rich, diverse communication
- **Low entropy (H ≈ 0.5 bits)**: Few symbols used repeatedly → compressed language

**Interpretation:** Bandwidth constraints force low-entropy, reused symbols.

---

### Compression & Information Bottleneck

**Shannon's Source Coding Theorem:**

The minimum bits needed to transmit message = entropy of source.

When bandwidth B < entropy H:

- Agents must **compress** (reduce vocabulary or redundancy)
- Some information lost → performance trade-off
- **Natural selection** toward minimal sufficient symbols

**Information Bottleneck Method:**
$$L = \beta I(Z; X) - I(Z; Y)$$

Where:

- Z = compressed representation (communication)
- X = full observation
- Y = task success
- β = trade-off parameter (bandwidth cost)

---

### Emergent Communication in MARL

**Convention Emergence (Lewis, 2002):**

When agents repeatedly interact:

1. Random initial behavior
2. Coincidental success ("I did X, goal achieved")
3. Mutual reinforcement of same X
4. **Convention**: Stable, agreed-upon signals

**Empirical Evidence:**

- Multi-agent RL agents develop symbolic protocols (Foerster et al. 2016)
- Discrete communication outperforms continuous (Kapturowski et al. 2018)
- Agents develop human-like language structure under constraints (Ilia et al. 2019)

---

## 📚 Key References

### Multi-Agent Communication

1. **Foerster et al. (2016)** - "Learning to Communicate with Deep Multi-Agent RL"
   - First major work showing discrete comm improves coordination
   - Baseline we're extending

2. **Choi et al. (2018)** - "Learning Attentional Communication for Multi-Agent Cooperation"
   - Agents learn who to listen to
   - Attention mechanisms for selective messaging

3. **Prabhu et al. (2020)** - "Neural MMR-Mahjong Players: Evaluating Competitive Multi-Agent RL"
   - Scalability to 4+ agents
   - Emergent team coordination

### Communication Constraints & Efficiency

4. **Tishby & Schwartz (2015)** - "The Information Bottleneck Method"
   - Core theory: compression vs accuracy trade-off
   - Not yet applied to MARL comm systematically

5. **Xu et al. (2020)** - "Emergent Communication Through Negotiation"
   - Agents agree on vocabulary size
   - Cost-reward optimization

### Grid World & Cooperative Tasks

6. **Kumar et al. (2020)** - "The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games"
   - Grid-based environments
   - Cooperative task structure

### Natural Language Emergence (Inspiration)

7. **Kirby et al. (2008)** - "Cumulative Cultural Evolution and Language"
   - How constraints shape language structure
   - Bottleneck effect on communication

---

## 🎯 Research Gap We're Filling

### What Most Papers Do:

✅ Show communication improves performance  
✅ Propose new comm architectures  
✅ Test on specific tasks

### What **This Project** Does:

🔥 **Quantify compression** using entropy metrics  
🔥 **Systematically vary constraints** (bandwidth + cost)  
🔥 **Track symbol evolution** over time  
🔥 **Measure trade-offs** quantitatively  
🔥 **Provide open-source benchmark** for future work

---

## 🧬 Hypotheses We're Testing

### H1: Bandwidth → Compression

**Prediction:** As token limit decreases, vocabulary size and entropy decrease.  
**Mechanism:** Information bottleneck forces agents to drop redundant signals.

### H2: Cost → Reduction

**Prediction:** With communication penalty, agents send fewer messages.  
**Mechanism:** Cost-benefit optimization selects minimal sufficient vocabulary.

### H3: Compression-Performance Trade-off

**Prediction:** Extreme compression (1 token) severely damages performance.  
**Mechanism:** Task complexity requires minimum communication bandwidth.

### H4: Symbol Convergence

**Prediction:** Agents reuse same symbols across episodes (protocol stability).  
**Mechanism:** Convention emergence under repeated interaction.

---

## 📊 Metrics Justification

| Metric               | Why?                               | Interpretation                    |
| -------------------- | ---------------------------------- | --------------------------------- |
| **Vocabulary Size**  | Directly measures symbol diversity | Lower = more compressed           |
| **Entropy**          | Quantifies information content     | Lower = more predictable messages |
| **Redundancy**       | Repeats unnecessary signals        | Lower = more efficient            |
| **Success Rate**     | Task performance (outcome)         | Shows compression cost            |
| **Messages/Episode** | Communication volume               | Tracks agent strategy under cost  |
| **Symbol Frequency** | Which symbols emerge?              | Protocol structure                |

---

## 🔬 Technical Implementation Choices

### Why Discrete Communication?

- **Interpretable**: Each token = clear symbol
- **Testable**: Can directly measure vocabulary
- **Realistic**: Human language is discrete
- Alternative (continuous): Hard to measure compression

### Why Grid World?

- **Simple**: Easy to visualize agent behavior
- **Scalable**: Can test various grid sizes
- **Benchmark**: Established in MARL literature
- Alternative (complex): NxN agents, comm becomes harder to analyze

### Why DQN/PPO?

- **Proven**: Solid baseline in MARL
- **Modular**: Easy to add comm heads
- **Interpretable**: Value functions show agent reasoning
- Could extend: to policy gradient + attention

---

## 🚀 Future Extensions (Beyond Week 6)

### Information Bottleneck (IB) Mechanism

Force communication through learned latent bottleneck:

- Agents learn continuous vector Z
- Decoder recovers action from Z
- Constraint: I(Z; X) ≤ β bits
- Compare: discrete tokens vs learned IB

### Larger Agent Swarms

- 5-10 agents communicating
- Emergent group protocols?

### Curriculum Learning

- Start: unlimited comm → small band → no comm
- Track symbol emergence stages

### Natural Language Emergence

- Do agents discover compositionality?
- Example: "token_1 + token_2" = compound meaning?

### Human-Agent Communication

- Teach humans agent protocol
- Measure human learnability of emergent language

---

## 📖 Essential Reading (Recommended Order)

**For Everyone (Week 1):**

1. Foerster et al. (2016) - Core MARL comm work
2. Kirby et al. (2008) - Why constraints matter

**For RL Specialists (Member 2):** 3. Kumar et al. (2020) - Cooperative grid tasks 4. PPO & DQN original papers

**For Comm Specialists (Member 3):** 5. Choi et al. (2018) - Attention in comm 6. Tishby & Schwartz (2015) - Information bottleneck theory

**For Analysis (Member 4):** 7. Shannon (1948) - Origin of information theory 8. Modern papers on emergence metrics

---

## ⚡ Quick Theory Summary

### The Core Insight

**Without constraints:** Agents can afford redundant, rich communication.

**With constraints:** Agents optimize toward **minimal sufficient vocabulary**.

**Trade-off:** Extreme compression breaks task performance.

**Our contribution:** Quantify this trade-off with entropy metrics + empirical curves.


