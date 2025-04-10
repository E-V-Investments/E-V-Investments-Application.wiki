Since our repo is public (and even if it was private), we need to employ practices to prevent sensitive inputs, such as API Keys, from appearing in our code base and commit history. We will be running our application in 
* local environments (i.e. our personal laptops),
* GitHub Action runners (GitHub-hosted), 
* and, eventually, a cloud environment. 

Because of this, the preferable solution is one that works seamlessly across almost any environment. I believe environment variables are such a solution.

Accessing environment variables in a Python script:
```
import os

API_KEY = os.getenv("ALPACA_API_KEY")
SECRET_KEY = os.getenv("ALPACA_API_SECRET_KEY")
```


Setting environment variables in a local environment:
Windows Powershell
```
$env:ALPACA_API_KEY="your-api-key"
$env:ALPACA_API_SECRET_KEY="your-secret-key"
```

Mac/Linux
```
export ALPACA_API_KEY="your-api-key"
export ALPACA_API_SECRET_KEY="your-secret-key"
```

Setting environment variables for GitHub Actions:
1. Add secrets to Github Secrets
2. Pass the secrets in as environment variables in your CI/CD YAML file.
```
jobs:
  run-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run script with API keys
        env:
          ALPACA_API_KEY: ${{ secrets.ALPACA_API_KEY }}
          ALPACA_API_SECRET_KEY: ${{ secrets.ALPACA_API_SECRET_KEY }}
        run: python your_script.py
```