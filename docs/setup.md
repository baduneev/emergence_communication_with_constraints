# Setup Instructions

## Local Setup (5 min)

```bash
git clone https://github.com/your-org/emergent_communication.git
cd emergent_communication

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

Verify: `python -c "import numpy, pandas, matplotlib; print('✅ OK')"`

Run notebooks: `jupyter lab` → open `notebooks/01_grid_world_baseline.ipynb`

---

## Google Colab (Free GPU - Recommended for Training)

```python
# Cell 1: Setup
!pip install -r https://raw.githubusercontent.com/your-org/emergent_communication/main/requirements.txt
!git clone https://github.com/your-org/emergent_communication.git
%cd emergent_communication

# Cell 2: Mount Drive (optional)
from google.colab import drive
drive.mount('/content/drive')

# Cell 3: Run training
%run notebooks/01_grid_world_baseline.ipynb

# Cell 4: Save results
!cp -r results/ /content/drive/My\ Drive/
```

---

## Anaconda (Alternative)

```bash
conda create -n emergent-comm python=3.9
conda activate emergent-comm
pip install -r requirements.txt
```

---

## Troubleshooting

| Issue                       | Solution                                                            |
| --------------------------- | ------------------------------------------------------------------- |
| `ModuleNotFoundError: gym`  | `pip install gym`                                                   |
| `ImportError: torch`        | `pip install torch torchvision`                                     |
| Permission denied (Windows) | `python -m pip install -r requirements.txt`                         |
| Slow installation           | Use conda instead or `pip install --use-deprecated=legacy-resolver` |

---

## Next Steps

1. Read [CONTRIBUTING.md](../CONTRIBUTING.md) for Git workflow
2. Check [docs/team_roles.md](team_roles.md) for your assignment
3. Review [docs/weekly_milestones.md](weekly_milestones.md)
4. Start Week 1: Open `notebooks/01_grid_world_baseline.ipynb`

---

## Team Tips

**For training models:**

- Use Colab (free GPU)
- Save checkpoints to `results/`
- Log metrics in JSON

**For development:**

- Use local setup with Jupyter Lab
- Install dev tools: `pip install black pylint pytest`

**For code quality:**

```bash
black src/          # Format code
pylint src/         # Check style
pytest tests/       # Run tests
```

---

**Last Updated:** February 2026
