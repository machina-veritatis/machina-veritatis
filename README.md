# Machina-Veritatis
A machine of truth.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is the Truth, machine?" \
  | uvx machina-veritatis \
    --provider-api-key=sk-proj-... \
    --github-token=ghp_... 
```

Or, with a local pip installation:
```bash
pip install machina-veritatis
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
machina-veritatis multilogue.txt
```
Or:
```bash
machina-veritatis multilogue.txt > output.txt
```
Or:
```bash
machina-veritatis multilogue.txt > tmp && mv tmp multilogue.txt
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-veritatis
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-veritatis > tmp && mv tmp multilogue.txt
```
Or: 
```bash
(cat multilogue.txt; echo:"Theodotos: What do you think, Machina-Veritatis?") \
  | machina-veritatis
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-veritatis > tmp && mv tmp multilogue.txt
```
Or, if you have installed other machines:
```bash
cat multilogue.md | machina-veritatis \
  | summarizing-machine | judging-machine > summary_judgment.md
```

Or use it in your Python code:
```Python
# Python
import machina_veritatis
```
