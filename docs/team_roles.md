# Team Roles & Responsibilities (6 Members)

---

## 👨‍💻 Team Structure for Emergent Communication Project

### **Member 1: Project Lead & Environment Designer**

**Name:** Neev Badu
**Email:** neev.079bei015@tcioe.edu.np

**Responsibilities:**

- ✅ Overall project coordination & Git management
- ✅ Design grid world environment (size, resources, agents)
- ✅ Set up base repository structure
- ✅ Define agent action/observation spaces
- ✅ Schedule weekly meetings & sync progress
- ✅ Integrate components from all members

**Deliverables by Week:**

- **Week 1:** Grid world environment + basic rendering
- **Week 2:** Integrate communication module
- **Week 3:** Verify bandwidth constraint integration
- **Week 4:** Verify cost penalty integration
- **Week 5:** Aggregate all metrics
- **Week 6:** Final paper & repo cleanup

**Tools:** Git, Python, environment design docs  
**Success Metric:** All components integrate seamlessly

---

### **Member 2: Multi-Agent RL Implementation**

**Name:** Bibek Joshi 
**Email:** bibekjoshi34@gmail.com

**Responsibilities:**

- ✅ Implement DQN/PPO/A3C agents
- ✅ Design reward functions for task completion
- ✅ Training loops & convergence checks
- ✅ Agent-environment interaction layer
- ✅ Experience replay or policy gradient optimization
- ✅ Debugging agent learning behavior

**Deliverables by Week:**

- **Week 1:** Single agent baseline → 3-agent training (collaborative reward)
- **Week 2:** Agents learn communication is beneficial
- **Week 3:** Agents adapt to bandwidth constraints
- **Week 4:** Agents learn to reduce unnecessary messages
- **Week 5:** Performance metrics under all constraints
- **Week 6:** Final trained models + learning curves

**Tools:** PyTorch/TensorFlow, RL frameworks (OpenAI Gym, Stable Baselines3)  
**Success Metric:** Agents converge to >70% task success rate

---

### **Member 3: Communication Protocols & Messaging**

**Name:** Mandip Chettri 
**Email:** mandipchhetri49@gmail.com

**Responsibilities:**

- ✅ Design discrete communication channel
- ✅ Define symbol vocabulary (8 symbols initially)
- ✅ Message encoding/decoding pipelines
- ✅ Receiver attention/listening mechanism
- ✅ Symbol evolution tracking (which symbols emerge?)
- ✅ Message logging for analysis

**Deliverables by Week:**

- **Week 1:** Setup basic message passing (no implementation yet)
- **Week 2:** Discrete channel (8-symbol vocabulary, variable message length)
- **Week 3:** Add bandwidth constraint (4, 2, 1-token limits)
- **Week 4:** Add message cost penalties (variable by channel)
- **Week 5:** Symbol usage statistics & evolution visualization
- **Week 6:** Communication protocol analysis in paper

**Tools:** Python, message logging, symbol tracking  
**Success Metric:** Clear symbol emergence patterns detectable by Week 3

---

### **Member 4: Metrics & Analysis (Entropy, Compression)**

**Name:** Pradip Pokhrel  
**Email:** pradippokhrel2060@gmail.com

**Responsibilities:**

- ✅ Implement entropy calculator for messages
- ✅ Compute vocabulary size evolution
- ✅ Measure redundancy rate (repeated unnecessary signals)
- ✅ Compression ratio = (tokens sent) / (max possible)
- ✅ Statistical significance testing
- ✅ Create analysis plotting functions

**Deliverables by Week:**

- **Week 1:** Baseline metrics (no communication)
- **Week 2:** Entropy of unlimited communication
- **Week 3:** Compression metrics under bandwidth constraints
- **Week 4:** Effect of message costs on communication patterns
- **Week 5:** Statistical comparison across all conditions
- **Week 6:** Metrics visualization in paper figures

**Tools:** NumPy, SciPy, Matplotlib, Pandas  
**Success Metric:** Clear quantitative evidence of compression

---

### **Member 5: Experiments & Bandwidth Constraints**

**Name:** Sulav Paudel  
**Email:** paudelsulav5@gmail.com

**Responsibilities:**

- ✅ Run Stage 1 baseline experiments (no constraints)
- ✅ Run Stage 2 experiments (bandwidth: 4 → 2 → 1 token)
- ✅ Run Stage 3 experiments (communication cost penalties)
- ✅ Design hyperparameters (agents, episodes, learning rates)
- ✅ Manage compute resources (GPU/CPU allocation)
- ✅ Save experiment logs & checkpoints
- ✅ Document reproduciblility

**Deliverables by Week:**

- **Week 1:** Stage 1 baseline (50+ episodes, save logs)
- **Week 2:** Stage 1 with communication enabled
- **Week 3:** Stage 2 (4-token, 2-token, 1-token runs)
- **Week 4:** Stage 3 (cost penalty variations)
- **Week 5:** Long runs for statistical significance
- **Week 6:** Reproducibility guide + final datasets

**Tools:** Python scripts, Colab, TensorBoard, logging  
**Success Metric:** Clean dataset with >100 runs per condition

---

### **Member 6: Documentation, Visualization & Reproducibility**

**Name:** Chitra Raj Joshi  
**Email:** chitrajoshi5678@gmail.com

**Responsibilities:**

- ✅ Write comprehensive code documentation
- ✅ Create visualization functions (learning curves, heatmaps, symbol evolution)
- ✅ Write Jupyter notebook tutorials for reproducibility
- ✅ Generate publication-quality figures
- ✅ Create README's & setup guides
- ✅ Manage open-source licensing & citation
- ✅ Build interactive dashboards (optional)

**Deliverables by Week:**

- **Week 1:** Environment documentation + setup guide
- **Week 2:** Communication protocol documentation
- **Week 3:** Bandwidth constraint explanation + examples
- **Week 4:** Cost experiment guide
- **Week 5:** Analysis tutorial notebook
- **Week 6:** Final paper figures + reproducibility checklist

**Tools:** Markdown, Jupyter, Matplotlib, Plotly  
**Success Metric:** 1-click reproducibility for others

---

## 🗓️ Weekly Sync Schedule

**Every Friday 2-3 PM UTC:**

- ✅ 10 min: Each member updates progress
- ✅ 5 min: Blockers & dependencies
- ✅ 5 min: Next week plan

**Communication:** Slack/Discord for daily updates

---

## 📊 Dependency Map (Who depends on whom)

```
Member 1 (Environment) ←— Member 2 (Agents), Member 3 (Communication)
                    ↓
Member 5 (Experiments) ← All above ready
                    ↓
Member 4 (Metrics) ← Experiment logs ready
                    ↓
Member 6 (Visualization) ← All metrics computed
```

**Key**: Member 1 coordinates. Member 5 can't run until 1-3 done. Member 4 needs Member 5's logs. Member 6 needs everything.

---


## 📈 Success Criteria (Team-wide)

✅ Week 1: Environment running, agents train  
✅ Week 2: Communication channel working  
✅ Week 3: Bandwidth constraints measurable  
✅ Week 4: Cost penalties observed  
✅ Week 5: Metrics computed & significant  
✅ Week 6: Paper draft ready for submission


