# Emergent Communication Under Bandwidth Constraints

## 🎯 Core Research Question

**How do communication constraints force multi-agent systems to develop compressed and efficient symbolic protocols?**

When talking becomes costly or limited, do agents invent shorter, smarter language?

---

## 📋 Key Innovation

Most papers show communication improves coordination. **This research studies how compression emerges:**

- ✅ Quantifies compression using entropy and vocabulary size
- ✅ Analyzes bandwidth-performance trade-offs
- ✅ Evaluates communication cost penalties
- ✅ Tracks symbol evolution under constraints

---

## 🧪 Experimental Framework

### **Stage 1: Baseline (No Compression)**

- 3 agents in grid world
- Unlimited communication
- Measures: Success rate, vocabulary size, message entropy

### **Stage 2: Bandwidth Constraint**

- Limit: 4 tokens → 2 tokens → 1 token
- Measures: Task performance, compression ratio, symbol patterns

### **Stage 3: Communication Cost**

- Negative reward for sending messages
- Measures: Message reduction, minimal coding, efficiency

---

## 📊 Metrics

1. **Vocabulary Size**: Distinct symbols used
2. **Entropy**: $H = -\sum p(x) \log p(x)$ (lower = more compressed)
3. **Redundancy Rate**: Unnecessary repeated signals
4. **Compression–Performance Tradeoff**: Bandwidth vs efficiency curve

---

## 🗂️ Project Structure

```
emergent_communication/
├── README.md                          # This file
├── CONTRIBUTING.md                    # 📖 Git workflow guide (MUST READ!)
├── SETUP.md (in docs/)                # 🚀 Installation & setup instructions
├── docs/
│   ├── SETUP.md                      # Installation & Colab setup
│   ├── CONTRIBUTING.md               # Fork/PR workflow guide
│   ├── team_roles.md                 # 6-member team assignments
│   ├── weekly_milestones.md          # 6-week plan with deliverables
│   └── theoretical_background.md     # Literature & concepts
├── notebooks/
│   ├── 01_grid_world_baseline.ipynb          # Week 1: Base RL environment
│   ├── 02_communication_channel.ipynb        # Week 2: Add comm module
│   ├── 03_bandwidth_constraints.ipynb        # Week 3: Token limits
│   └── 04_communication_cost.ipynb           # Week 4: Cost penalty
├── src/
│   ├── __init__.py
│   ├── environment.py                # Grid world implementation
│   ├── agents.py                     # Multi-agent RL agents
│   ├── communication.py              # Discrete communication channel
│   ├── metrics.py                    # Entropy, compression calculations
│   └── utils.py                      # Helper functions
├── experiments/
│   ├── stage1_baseline.py            # Stage 1 experiment script
│   ├── stage2_bandwidth.py           # Stage 2 experiment script
│   └── stage3_cost.py                # Stage 3 experiment script
├── results/                          # Output: logs, plots, analysis
├── .gitignore                        # Git ignore rules
├── requirements.txt                  # Dependencies
└── LICENSE                           # Open-source (MIT/Apache 2.0)
```

---

## 🚀 Quick Start

### Prerequisites

```bash
python 3.8+
pip install numpy torch gym matplotlib tensorboard
```

### Run Baseline Notebook

1. Open `notebooks/01_grid_world_baseline.ipynb`
2. Run in Jupyter/Colab
3. Observe agent learning in grid world

### Train in Colab

```python
!git clone https://github.com/your-org/emergent_communication.git
%cd emergent_communication
!pip install -r requirements.txt
# Then run notebooks or experiments
```

---

## 👥 Team Collaboration (6 Members)

See [docs/team_roles.md](docs/team_roles.md) for detailed assignments.

**Role Overview:**

- **Member 1 (Lead)**: Project coordination, environment design
- **Member 2**: Multi-agent RL implementation
- **Member 3**: Communication protocols & messaging
- **Member 4**: Metrics & analysis (entropy, compression)
- **Member 5**: Experiments & bandwidth constraints
- **Member 6**: Documentation, visualization, reproducibility

---

## 📅 6-Week Timeline

| Week | Focus         | Deliverable           | Owner      |
| ---- | ------------- | --------------------- | ---------- |
| 1    | Baseline RL   | Grid world + agents   | Member 1+2 |
| 2    | Communication | Discrete channel      | Member 3   |
| 3    | Bandwidth     | Token constraints     | Member 5   |
| 4    | Cost          | Communication penalty | Member 5   |
| 5    | Analysis      | Entropy + metrics     | Member 4   |
| 6    | Paper         | Results + writing     | All        |

## 🚀 Getting Started

### Quick Links

- **📖 Setup Guide:** [docs/SETUP.md](docs/SETUP.md) - Installation for local or Colab
- **🤝 Contributing Guide:** [CONTRIBUTING.md](CONTRIBUTING.md) - **MUST READ for team members!**
  - Fork workflow explained
  - Branch naming conventions
  - Pull request process
  - Git commands for team members
- **👥 Team Assignments:** [docs/team_roles.md](docs/team_roles.md)
- **📅 Weekly Milestones:** [docs/weekly_milestones.md](docs/weekly_milestones.md)

### For Team Members (Internal)

⚠️ **IMPORTANT:** All team members must follow the Git workflow in [CONTRIBUTING.md](CONTRIBUTING.md)

**Quick start:**

```bash
# 1. Fork repo on GitHub (https://github.com/your-org/emergent_communication/fork)
# 2. Clone your fork and set up remotes
git clone https://github.com/YOUR-USERNAME/emergent_communication.git
cd emergent_communication
git remote add upstream https://github.com/your-org/emergent_communication.git

# 3. Create feature branch for your week
git checkout -b week1/your-task

# 4. Make changes, test, commit
# 5. Push to your fork and create PR
git push origin week1/your-task
# Create PR on GitHub

# See CONTRIBUTING.md for detailed workflow!
```

### For External Contributors

Welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for:

- How to fork
- Branch naming conventions
- Commit message guidelines
- Pull request process
- Code review expectations

---

## 📚 Citation

If this code helps your research, please cite:

```bibtex
@software{emergent_comm_2026,
  title={Emergent Communication Under Bandwidth Constraints},
  author={IEEE Thapathali Research & Development Team},
  year={2026},
  url={https://github.com/your-org/emergent_communication}
}
```

---

## 📖 References

- Lewis, D. (2002). Convention: A Philosophical Study.
- Foerster et al. (2016). Learning to Communicate with Deep Multi-Agent Reinforcement Learning.
- Choi et al. (2018). Learning Attentional Communication for Multi-Agent Cooperation.
- Information Bottleneck & Compression papers (see [theoretical_background.md](docs/theoretical_background.md))

---

## 📝 License

MIT License - Open source for research & educational use

---

## 📧 Contact & Support

**Questions?**

1. Check [SETUP.md](docs/SETUP.md) for installation issues
2. Check [CONTRIBUTING.md](CONTRIBUTING.md) for Git workflow
3. Review [team_roles.md](docs/team_roles.md) for team structure
4. Ask on team Slack/Discord
5. Open GitHub issue

**For team members:** See [weekly_milestones.md](docs/weekly_milestones.md) for contact information

