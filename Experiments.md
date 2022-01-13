## Run an experiment
### Requirements
- python 3.9

Install requirements:
```bash
pip install -r requirements.txt
```
Download the dataset
```bash
dvc pull dataset/Visdrone2020-CC/raw
```
Run an experiment with DVC
```bash
dvc exp run
```
