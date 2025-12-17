# Criador de Atas (v2)

## Deploy
- `requirements.txt` + `packages.txt` no repositório.
- No Streamlit Cloud: Settings → Secrets:
```toml
OPENAI_API_KEY="..."
```

## GPT (Structured Outputs)
Esta versão usa `text.format` com `type: json_schema`, incluindo `name`, `strict` e `schema`.
