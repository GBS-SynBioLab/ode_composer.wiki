This repo uses pre-commit to check your commit before it gets into the git database. You can check the current configuration [Here](https://github.com/zoltuz/ode_composer_py/blob/master/.pre-commit-config.yaml):

Tutorial: https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/

## installation
First, install the precommit package
```
pip install pre-commit
```
(if missing, create a precommit config: .pre-commit-config.yaml)

```
$ pre-commit install
pre-commit installed at .git/hooks/pre-commit
```

## debugging
You can run your pre-commit script without invoking a git commit:
```
pre-commit run --all-files
```