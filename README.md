# AI4I

## Data Source

[AI4I](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

## Virtual Enviroment

### Setup

```text
conda env create -f environment.yml --name myenv
```

### Generating the .yml file
```bash
conda env export --from-history --no-builds | grep -vE "^(name|prefix): " > environment.yml
```

```cmd
conda env export --from-history --no-builds | findstr /v "^name: ^prefix:" > environment.yml
```

```powershell
conda env export --from-history --no-builds | Where-Object { $_ -notmatch '^(name|prefix):' } | Set-Content environment.yml
```

