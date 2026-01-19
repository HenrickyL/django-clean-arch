# django-clean-arch

## init

* Enviroment: `python3 -m venv venv` 
    - Activate: `. venv/bin/activate` / `venv\Scripts\Activate.ps1`(windows)
    - Deactivate: `deactivate`
* pylint
    - `pip install pylint`
    - `pylint --generate-rcfile > .pylinctrc`
    - ```
        disable=
        C0116, # missing-function-docstring
        E0015, # no-value-for-parameter
        C114, # missing-module-docstring
        W0703, # Catching too general exception Exception
        C0209, # Multiple-statements
        C0321, # multiple-statements
        W0221, # Arguments-differ
        R0801, # Duplicate-code
    ``