Welcome to Peter's OSCAL-Pydantic wiki.

Things I'd like to work on:

- Importing Login's GitLab json (https://github.com/18F/identity-devops/tree/main/doc/compliance) into Oscal-Pydantic
- Defining the SSP with Pydantic and exporting as syntacticaly identical json.

# Notes

## 2023-12-14 &amp; 2024-05-16

I earlier set this up with `venv` so to get restarted:

```sh
source venv_name/bin/activate
python3 ssp.py
```

More detailed steps on MacOS 14, assuming 3.11 is installed. Python 3.12 has
`typing.TypVar` issues that aren't in 3.11.

```shell
git clone git@github.com:pburkholder/oscal-pydantic.git
cd oscal-pydantic
alias python=python3.11
alias pip=pip3.11
python -m venv oscal-pydantic-env
source oscal-pydantic-env/bin/activate
pip install -r requirements.txt
pip install oscal_pydantic
python ssp.py
deactivate
```

The `python ssp.py` emits this:

```json
{"statement_id": "au_01_smt", "uuid": "f7735e4e-9e13-5b38-998d-1c79b70d4dc2", "props": null, "links": null, "responsible_roles": null, "by_components": null, "remarks": "This is a remark"}
```

While this admittedly is just a single atom of the complex protein that's an SSP, 
it has me wondering whether one could structure an SSP etc as python
libraries that one can import or inherit from in a way that's more tractable
than dealing with reams of json/yaml/xml. And whether common boilerplat
in a document could be generated from simple functions instead otherwise
pasted in.



### Tools notes

https://github.com/GoComply/fedramp seems to be OSS Word generator...

## 2023-12-20 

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


### Conversation with Fen of CivicActions


Fen uses (used) the cloud.gov cg-compliance-docs - see https://github.com/CivicActions/compliance-docs

Fen in 2016 wrote an SSP by hand and swore it would be the last time.

SSP-toolkit has been leveraged 7 or 8 times for DoD, D. Education, HHS. 

Component examples:
- AWS
- Drupal
  - Password module

Some automated evidence gathering using Ansible is in place, but not in GitHub.
Tools include ZAP, OpenScap, port scans, priv user checks

AJ and Fen agree than the way SSPs are done is just wrong. It's an analog solution to
a digital problem. Screenshots could be obsolete w/in minutes of capture. Too many
controls are not subject to automated assessment. If they can't be continually assessed
they're kind of useless.

Controls like PS family could refer to an existing document, with signatures by X & Y, within 
the last Z months.

ssp-template to oscal: Reads final SSP as YAML, convert to pydantic, then to valid OSCAL. Component
assembly done upstream with openControl.

OSCAL-based component-ization is hard, since the it won't account for local tailoring of 800-53.

Fen agrees there's promise in the notion of a project like OSCAL Pydantic to write controls
in Python, and then use the inherent composability/inheritance of actual code.

Mitre has a rich library of InSpec (and OSCAL?). Heimdal?

## 2023-12-27

### Some notes the FedRAMP SSP OSCAL Template

I finally dug into what an OSCAL SSP looks like.

* All the controls are provided by Components
* "The System" is a component
* The leveraged IaaS is a component
* The external services are components
    * In the example, there's an external email service
* Any service with port/protocol is a component
* all cryptomodules are components

If my logging service is a component, I think we would nest its crypto module
with the logging service

The key sections are:

* metadata
* import-profile
    * Which baseline (profile) we're being evaluated against, e,g. FedRAMP®
      Moderate r5
* system characteristics
    * Ids, 
* inventory is a section of the SSP(!)
* the controls in the template are the XX-1s, except also: AC-2 and SI-8.

### Coding thoughts

I'm having a hard time getting started with coding. I'm not sure what's 
lacking from the what's currently implemented vs. the data model.

### Reading/watching thoughs

- [ ] Google Cloud approach to adopting OSCAL internally and for their customers around the world (FedRAMP and DISA included) . Phil Venables and his team presented in May 2023 at our OSCAL conference.
### Coding thoughts

I'm having a hard time getting started with coding. I'm not sure what's 
lacking from the what's currently implemented vs. the data model.

RS says catalogs are now done, but nothing else.

```python
from oscal_pydantic import document
with open("./tests/resources/NIST_SP-800-53_rev5_catalog.json") as catalog_file:
  catalog_bytes = catalog_file.read()
test_catalog = document.Document.model_validate_json(catalog_bytes)  

test_catalog.catalog.controls # empty
test_catalog.catalog.metadata
test_catalog.catalog.groups # huge
group_ac = test_catalog.catalog.groups.pop(0)
ac1 = group_ac.pop(0)
```

### Reading/watching thoughs

- [ ] Google Cloud approach to adopting OSCAL internally and for their
  customers around the world (FedRAMP and DISA included) . Phil Venables and
  his team presented in May 2023 at our OSCAL conference.


