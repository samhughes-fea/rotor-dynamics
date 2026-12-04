# U0 · Installation

rotor-dynamics needs Python 3.11 or later and NumPy.

```bash
pip install "rotor-dynamics @ git+https://github.com/samhughes-fea/rotor-dynamics"
```

For development, with the tests and the documentation tools:

```bash
git clone https://github.com/samhughes-fea/rotor-dynamics
cd rotor-dynamics
pip install -e ".[test,docs]"
pytest -q
```
