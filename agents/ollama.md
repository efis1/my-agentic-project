# Ollama Local Model Role

## Model

Llama 3.2 8B running in a sibling Ollama container.

## Primary Role

Use the local model for:

- Cheap summaries
- Simple reviews
- Offline/local reasoning
- Log summarization
- First-pass code explanations

## Limitations

Do not rely on the local model alone for:

- Complex architecture decisions
- Security-sensitive changes
- Large refactors
- Final merge approval
