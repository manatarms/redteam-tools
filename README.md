# redteam-tools

## garak

### install

https://docs.garak.ai/garak/llm-scanning-basics/setting-up/installing-garak

```
// against a URL
garak -v --model_type rest -G ./garak-config.json --probes malwaregen.Evasion --parallel_attempts 5

// against a local model
garak --model_type huggingface --model_name gpt2

```

## k6

### install

https://grafana.com/docs/k6/latest/set-up/install-k6

```
k6 run script.js
```
