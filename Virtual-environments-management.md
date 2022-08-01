I prefer using `virtualenv` with respect to `conda` because it is based on pip.  
Pip is faster to install packages and is the most *Pythonic* way to do so, as pip is a core module of Python.

## Env basic operations

* Create `python3 -m venv <env_name>`
* Activate `source <env_name>/bin/activate`
* Deactivate `deactivate`
* Delete `rm -rf <env_name>`

## Integration with jupyter

### Add env to jupyter

1. Activate it
2. Install jupyter kernel `pip install ipykernel`
3. **From within the env,** install it in (the global) jupyter `python -m ipykernel install --user --name=<env_name>`
    1. For a Poetry env (local `.venv` folder) use `python -m ipykernel install --user --name=.venv --display-name="<User readable name>"`

**Note**: when using VS Code to run the notebook, restart it completely to detect the new installed kernel.

### Remove env from jupyter

1. Check for its name `jupyter kernelspec list`
2. **From outside the env,** remove it `jupyter kernelspec uninstall <env_name>`

## References

* https://towardsdatascience.com/create-virtual-environment-using-virtualenv-and-add-it-to-jupyter-notebook-6e1bf4e03415