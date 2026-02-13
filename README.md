# Visualisation Group Work

In this repo you will find the assignment and data for our visualisation group work. Have a look at this [file](2-visualisation-task.md) for a detailed description of the task.

## Virtual Environment

In this repo you will find a [requirements.txt](requirements.txt) file. It contains all the libraries you will need for this exercise.

Plotly in Jupter Lab requires node. If you haven't installed it yet, you can do it with the following commands:

```sh
brew update
brew install node
```

You can install the virtual environment and the required packages like this:

```sh
pyenv local 3.9.4 
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip  
pip install -r requirements.txt
```