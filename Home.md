Welcome to Peter's OSCAL-Pydantic wiki.

Things I'd like to work on:

- Importing Login's GitLab json (https://github.com/18F/identity-devops/tree/main/doc/compliance) into Oscal-Pydantic
- Defining the SSP with Pydantic and exporting as syntacticaly identical json.

# Notes

## 2023-12-14

I earlier set this up with `venv` so to get restarted:

```sh
source venv_name/bin/activate
python3 ssp.py
```

Tools notes

https://github.com/GoComply/fedramp seems to be OSS Word generator...

# 2023-12-20 

Today - 11 am with Fen
09:05:25 working on v2
- [ ] Set up to run tests
- [ ] Run them
- [ ] Add a failing test
- [ ] Connect with Robert on GChat


Notes
- Cleaned up venv, vscode asks for a valid interpreter, finds 3.11.6....
- Running tests - pytest discovery error
- I seem to have lost the venv, oops, so try again..:



```
python3 -m venv python3.11
activate
source python3.11/bin/activate
./python3.11/bin/python -m pytest -p vscode_pytest --collect-only .
pip install -r requirements.txt
```

Ok, still failing. Seems the code has `pyproject.toml`, with build-backend: setuptools

Following internet advice, `pip install .`

I've made this overcomplicated by trying to glean stuff from vscode hooks, instead of working 
from the basics. In short, `pip install pytest`
and then  `pytest` works from the CLI.

I have in VScode installed `python` and enabled 
python.testing.pytestEnabled to true, following RS's suggestion.


