# 6-Week Milestone Plan

---

## 📅 Week 1: Baseline RL in Grid World

### 🎯 Objective

Establish foundational multi-agent RL environment with no communication constraints.

### 👥 Team Assignments

| Member | Task                                 | Deliverable                              |
| ------ | ------------------------------------ | ---------------------------------------- |
| 1      | Design grid world (3x3 to 5x5 grid)  | `src/environment.py`                     |
| 1      | Define action space & resource types | Config file + docstring                  |
| 2      | Implement DQN/PPO agent              | `src/agents.py` (single agent first)     |
| 2      | Design reward function               | Task completion bonus                    |
| 2      | Training loop                        | Convergence to ~70% task success         |
| 6      | Write setup guide                    | `docs/WEEK1_SETUP.md`                    |
| 6      | Create baseline notebook             | `notebooks/01_grid_world_baseline.ipynb` |

### 📋 Detailed Tasks

**Member 1 (Grid World Design):**

```python
# src/environment.py
- GridWorld class
- agents: N=3
- grid_size: 5x5
- resources: (food, goal)
- observation: local_grid (3x3 around agent)
- action_space: [up, down, left, right, noop]
- reward_fn:
  - task_complete: +100
  - per_step: -1
  - collision: -5
```

**Member 2 (Multi-Agent RL):**

```python
# src/agents.py
- DQNAgent or PPOAgent
- Store: Q-table or policy network
- act(observation) → action
- learn(experience_batch)
Training loop:
- For episodes in N_episodes:
  - Collect experience
  - Update agents
  - Log reward
```

**Member 6 (Notebook):**

```jupyter
# notebooks/01_grid_world_baseline.ipynb
Cells:
1. Import & setup
2. Create 3-agent environment
3. Untrained agents (random policy)
4. Training loop with matplotlib animation
5. Learning curves (reward over episodes)
6. Success rate tracking
7. Interpretation: agents learn to cooperate?
```

### ✅ Success Metrics (Week 1)

- [ ] Environment renders correctly
- [ ] Agents train without errors
- [ ] Success rate increases over 500+ episodes
- [ ] Baseline notebook runs end-to-end in Colab
- [ ] All team members can reproduce results

### 📊 Expected Results

- **Success Rate:** 0% → 70%+ by episode 500
- **Avg Reward:** -5 → +80 per episode
- **Training Time:** <10 min on Colab GPU

---

## Week 2: Communication Channel

### 🎯 Objective

Add discrete communication layer; agents learn communication is beneficial.

### 👥 Team Assignments

| Member | Task                                     | Deliverable                                |
| ------ | ---------------------------------------- | ------------------------------------------ |
| 1      | Integrate communication into env         | Observation includes messages              |
| 3      | Design discrete channel (8-symbol vocab) | `src/communication.py`                     |
| 3      | Message encoding/decoding                | token_to_symbol, symbol_to_token           |
| 2      | Update agent network for comm            | Comm logits + action logits                |
| 2      | New reward for useful messages           | R += bonus if task_success increases       |
| 4      | Setup metric logging                     | Message counts, entropy                    |
| 6      | Communication tutorial notebook          | `notebooks/02_communication_channel.ipynb` |

### 📋 Detailed Tasks

**Member 3 (Communication Protocol):**

```python
# src/communication.py
Vocabulary = {0: 'silence', 1-7: 'meaningful_tokens'}
Channel class:
- broadcast(agent_id, token) → all agents receive
- log_message(sender, token, recipient)
- get_message_log() → DataFrame
```

**Member 2 (Updated Agent):**

```python
# Update src/agents.py
- Input: observation + heard_messages
- Output: (action_logits, comm_token_logits)
- Dual heads: action_head + comm_head
- Learn which agents benefit from messages
```

**Member 4 (Metrics):**

```python
# src/metrics.py
def entropy(message_distribution):
    return -sum(p * log(p))

def vocabulary_size(messages):
    return len(set(messages))

def message_count_per_episode():
    pass
```

### ✅ Success Metrics (Week 2)

- [ ] Agents receive messages correctly
- [ ] Vocabulary size = 8 (not reduced yet)
- [ ] Success rate stays ≥70%
- [ ] Communication messages logged
- [ ] Entropy baseline measured (~2.0 bits for uniform 8-symbol)

### 📊 Expected Results

- **Entropy:** ~2.85 bits (log₂8) for random messages
- **Vocabulary Used:** 7-8 symbols
- **Success Rate:** 70%+ (same as Week 1)

---

## Week 3: Bandwidth Constraints

### 🎯 Objective

Enforce token limits (4→2→1 tokens); measure compression.

### 👥 Team Assignments

| Member | Task                           | Deliverable                                |
| ------ | ------------------------------ | ------------------------------------------ |
| 5      | Run Stage 2 experiments        | 3 conditions: 4, 2, 1-token limits         |
| 3      | Implement bandwidth constraint | Max tokens per episode                     |
| 1      | Add constraint tracking to env | Message queue enforcement                  |
| 2      | Update reward for compression  | Small penalty for over-communicating       |
| 4      | Compute compression metrics    | vocab_size, entropy, redundancy            |
| 6      | Constraint analysis notebook   | `notebooks/03_bandwidth_constraints.ipynb` |

### 📋 Detailed Tasks

**Member 3 (Bandwidth Limit):**

```python
# src/communication.py
class BandwidthConstrainedChannel:
    def __init__(self, max_tokens_per_episode):
        self.max_tokens = max_tokens_per_episode
        self.tokens_used = 0

    def broadcast(self, token):
        if self.tokens_used < self.max_tokens:
            send(token)
        else:
            send(silence_token)  # No bandwidth
        self.tokens_used += 1
```

**Member 5 (Run Experiments):**

```
3 experimental configurations:
1. max_tokens=100 (unlimited baseline)
2. max_tokens=4 per episode
3. max_tokens=2 per episode
4. max_tokens=1 per episode (extreme)

For each: run 50 episodes × 5 random seeds
Save: reward_curves, message_logs, success_rates
```

**Member 4 (Analysis):**

```python
def compression_ratio(actual_tokens, max_tokens):
    return actual_tokens / max_tokens

def redundancy_rate(messages):
    # Fraction of repeated symbols
    pass

Results table:
| Condition | Vocab Size | Entropy | Redundancy | Success Rate |
```

### ✅ Success Metrics (Week 3)

- [ ] Bandwidth limits enforced correctly
- [ ] Success rate degrades gracefully (100% → 50% → 20%)
- [ ] Vocabulary size reduces under constraint
- [ ] Entropy decreases (compression emerges)
- [ ] Compression ratio measurable

### 📊 Expected Results

| Tokens/Episode | Vocab Size | Entropy (bits) | Success Rate |
| -------------- | ---------- | -------------- | ------------ |
| Unlimited      | 7-8        | 2.8            | 75%          |
| 4              | 6-7        | 2.4            | 70%          |
| 2              | 4-5        | 1.8            | 55%          |
| 1              | 2-3        | 0.9            | 25%          |

---

## Week 4: Communication Cost

### 🎯 Objective

Add negative reward for communication; study trade-offs between cost and performance.

### 👥 Team Assignments

| Member | Task                               | Deliverable                                     |
| ------ | ---------------------------------- | ----------------------------------------------- |
| 5      | Run Stage 3 experiments            | Cost penalties: 0, -0.5, -1.0, -2.0 per message |
| 1      | Update reward structure            | R_total = R_task + R_communication_cost         |
| 2      | Study optimal communication policy | When do agents choose silence?                  |
| 4      | Compute trade-off curves           | Cost vs performance Pareto frontier             |
| 6      | Cost experiment notebook           | `notebooks/04_communication_cost.ipynb`         |

### 📋 Detailed Tasks

**Member 1 (Reward Update):**

```python
# src/environment.py
def get_reward(self, action_taken, comm_sent, task_success):
    r_task = 100 if task_success else 0
    r_step = -1  # per-step cost
    r_comm = -cost_per_message if comm_sent else 0  # NEW
    return r_task + r_step + r_comm
```

**Member 5 (Experiments):**

```
4 cost conditions:
1. cost_per_message = 0 (baseline)
2. cost_per_message = -0.5
3. cost_per_message = -1.0
4. cost_per_message = -2.0

For each: 50+ episodes, 3+ seeds
Plot: Reward vs communication count
```

**Member 4 (Trade-off Analysis):**

```python
# Create Pareto frontier
# X-axis: avg messages per episode
# Y-axis: success rate
# Shows optimal communication levels
```

### ✅ Success Metrics (Week 4)

- [ ] Agents reduce messaging under cost
- [ ] Success rate vs communication trade-off measurable
- [ ] Minimal sufficient vocabulary emerges
- [ ] Clear "optimal communication" point visible

### 📊 Expected Results

| Cost/Message | Avg Messages | Entropy | Success Rate |
| ------------ | ------------ | ------- | ------------ |
| 0            | 8.5          | 2.8     | 75%          |
| -0.5         | 6.2          | 2.3     | 72%          |
| -1.0         | 3.1          | 1.5     | 65%          |
| -2.0         | 0.8          | 0.4     | 40%          |

---

## Week 5: Analysis & Metrics

### 🎯 Objective

Compute all metrics; produce publication-quality visualizations.

### 👥 Team Assignments

| Member | Task                             | Deliverable                                  |
| ------ | -------------------------------- | -------------------------------------------- |
| 4      | Aggregate all experiment results | Consolidated data table                      |
| 4      | Statistical significance testing | t-tests, confidence intervals                |
| 4      | Create comparison plots          | Learning curves, heatmaps, entropy evolution |
| 6      | Analysis visualization notebook  | `notebooks/05_analysis_and_metrics.ipynb`    |
| 6      | Generate publication figures     | For paper (4-6 main figures)                 |

### 📋 Detailed Tasks

**Member 4 (Comprehensive Analysis):**

```python
# Compute across all stages & conditions:
1. Vocabulary size evolution (per episode)
2. Entropy trajectory
3. Redundancy analysis
4. Success rate comparison
5. Communication efficiency (reward/message_sent)
6. Symbol usage frequency heatmaps

Tests:
- ANOVA across conditions
- Correlation: entropy vs success rate
- Regression: bandwidth → compression
```

**Member 6 (Visualization):**

```
Figures for paper:
1. Grid world screenshot + agent example
2. Learning curves (Stage 1 vs Stage 2 vs Stage 3)
3. Entropy reduction under bandwidth constraints
4. Symbol frequency heatmap (which tokens used?)
5. Compression-Performance Pareto frontier
6. Message cost impact on communication
```

### ✅ Success Metrics (Week 5)

- [ ] All experiments aggregated into 1 table
- [ ] Statistical significance established
- [ ] 6+ publication-quality figures
- [ ] Analysis notebook runs end-to-end
- [ ] Clear narrative: "compression emerges under constraints"

### 📊 Example Output

**Table: Compression Metrics Summary**

| Stage | Condition | Vocab | Entropy (bits) | Redundancy | Success % |
| ----- | --------- | ----- | -------------- | ---------- | --------- |
| 1     | Baseline  | 7.2   | 2.78           | 0.15       | 74        |
| 2     | 4 tokens  | 6.1   | 2.34           | 0.08       | 70        |
| 2     | 2 tokens  | 4.3   | 1.82           | 0.04       | 55        |
| 2     | 1 token   | 2.8   | 0.92           | 0.02       | 25        |
| 3     | Cost=-0.5 | 6.8   | 2.52           | 0.12       | 72        |
| 3     | Cost=-1.0 | 4.2   | 1.43           | 0.03       | 65        |
| 3     | Cost=-2.0 | 2.1   | 0.61           | 0.01       | 40        |

---

## Week 6: Paper Writing & Release

### 🎯 Objective

Write research paper; clean up codebase; prepare open-source release.

### 👥 Team Assignments

| Member  | Task                                 | Deliverable                         |
| ------- | ------------------------------------ | ----------------------------------- |
| **All** | Joint paper writing                  | arXiv preprint (8-10 pages)         |
| 1       | Methods section                      | Environment + experimental design   |
| 2       | Results section (agent behavior)     | Agent learning, emergent policies   |
| 3       | Results section (communication)      | Protocol analysis, symbol evolution |
| 4       | Results section (metrics)            | Entropy, compression trade-offs     |
| 5       | Results section (experiments)        | All stage results + reproducibility |
| 6       | Introduction + Discussion + abstract | Narrative + implications            |
| 1       | Code cleanup                         | Comments, docstrings, README        |
| 6       | Reproducibility checklist            | 1-click run instructions            |

### 📋 Paper Structure

```
1. Title: "Emergent Communication Under Bandwidth Constraints"
2. Abstract (150 words)
   - Problem: agents + constraints
   - Method: RL with entropy tracking
   - Results: compression emerges quantitatively
3. Introduction (1-2 pages)
   - Motivation: communication is costly
   - Prior work: Lewis conventions, MARL comm
4. Methods (2 pages)
   - Grid world environment
   - RL agent architecture
   - Discrete communication channel
   - Metrics: entropy, vocab, redundancy
5. Results (3-4 pages)
   - Stage 1: baseline (unlimited comm)
   - Stage 2: bandwidth constraints
   - Stage 3: communication cost
   - Quantitative comparison (table + figures)
6. Discussion (1-2 pages)
   - Why does compression emerge?
   - Theoretical implications
   - Future work: info bottleneck, larger alphabets
7. References
```

### 📋 Detailed Tasks

**Joint Paper Writing (All Members):**

- Day 1: Outline + assign sections
- Day 2-3: Write sections in parallel
- Day 4: Integrate + edit for clarity
- Day 5: Final figures + citations
- Day 6: arXiv submission

**Member 1 (Code Clean-up):**

```
- Add docstrings to all functions
- Type hints: def func(x: np.ndarray) → float:
- Remove debug prints
- Add LICENSE file (MIT)
- Update README with final results
```

**Member 6 (Reproducibility):**

```
Checklist:
- [ ] Requirements.txt with exact versions
- [ ] 1-command setup script
- [ ] Notebooks run in fresh Colab kernel
- [ ] Results reproducible ±2%
- [ ] CONTRIBUTING.md for future contributors
- [ ] Citation instructions
```

### ✅ Success Metrics (Week 6)

- [ ] 8-10 page paper draft complete
- [ ] Figures: 4-6, publication quality
- [ ] arXiv preprint uploaded
- [ ] GitHub repo fully documented
- [ ] Open-source release ready (MIT license)
- [ ] Reproducibility ≥90% match to paper results

### 📊 Final Paper Results Section Example

> **Finding 1: Compression Under Bandwidth Constraints**
>
> When communication limit reduced from unlimited to 1 token/episode:
>
> - Vocabulary size: 7.2 → 2.8 symbols (61% reduction)
> - Entropy: 2.78 → 0.92 bits (67% reduction)
> - Success rate: 74% → 25% performance trade-off
>
> This demonstrates quantitative compression emerges.

---

## 📋 Cross-Week Dependencies

```
Week 1: Environment + Agents
  ↓
Week 2: Communication (depends on Week 1)
  ↓
Week 3: Bandwidth (depends on Week 2)
  ↓
Week 4: Cost (depends on Week 3)
  ↓
Week 5: Metrics & Analysis (depends on Weeks 3-4)
  ↓
Week 6: Paper (depends on Week 5)
```

**Critical Path:** Member 1 → (Member 2 + Member 3) → Member 5 → Member 4 → Member 6

---

## 🚨 Risk Mitigation

| Risk                         | Likelihood | Mitigation                                        |
| ---------------------------- | ---------- | ------------------------------------------------- |
| Agents won't learn           | Medium     | Start with reward shaping; simpler 3×3 grid       |
| Communication channel buggy  | Medium     | Unit tests for message passing by Day 3 Week 2    |
| Experiments slow             | High       | Use smaller grids, fewer episodes for prototyping |
| Statistical noise            | Medium     | Run 3+ seeds per condition; 50+ episodes          |
| Paper writing takes too long | High       | Draft outline by Wednesday Week 6                 |

---

## ✅ Final Checklist (Week 6 End)

- [ ] All code on GitHub with MIT license
- [ ] 8-10 page paper submitted to arXiv
- [ ] Notebook tutorial: colab.research.google.com/drive/... (shareable link)
- [ ] Results table in paper matches GitHub `results/final_metrics.csv`
- [ ] Reproducibility ±2% confirmed
- [ ] Team todos completed
- [ ] Celebrate! 🎉

---

**Last Updated:** February 2026
