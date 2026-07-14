# Código inicial — SupportOps Agent

Starter usado no live coding da Aula 2. O backend simulado, os dados e o modelo de saída já estão prontos. Os pontos didáticos permanecem marcados com `TODO AULA`.

## Provedores de LLM suportados

Este projeto suporta dois provedores de LLM:

### Opção 1: Ollama (local)
Roda localmente na sua máquina. Requer download do modelo.

### Opção 2: OpenRouter (nuvem)
Roda na nuvem via API. Requer chave de API (tem planos gratuitos).

## Preparação

### Com Ollama (local)
```bash
python -m venv .venv
source .venv/bin/activate       # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
ollama pull qwen3:4b
python -m supportops.doctor
```

O Ollama precisa estar em execução. Em instalações desktop, normalmente ele inicia como serviço. Em Linux, pode ser necessário executar `ollama serve` em outro terminal.

### Com OpenRouter (nuvem)
```bash
python -m venv .venv
source .venv/bin/activate       # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Configure as variáveis de ambiente (ou crie um arquivo .env)
export LLM_PROVIDER=openrouter
export OPENROUTER_API_KEY=sua_chave_api_aqui
export OPENROUTER_MODEL=qwen/qwen3-4b

python -m supportops.doctor
```

Obtenha sua chave de API em: https://openrouter.ai/keys

## Primeiro contraste

```bash
python -m supportops.baseline TCK-4821
```

A baseline não possui tools e não tem como conhecer o ticket.

## Projeto a implementar

```bash
python -m supportops.main TCK-4821
```

No estado inicial, esse comando interrompe nos `TODO AULA`. Siga o guia incremental.

## Testes que já devem passar

```bash
pytest -q
```

## Variáveis de Ambiente

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `LLM_PROVIDER` | Provedor: `ollama` ou `openrouter` | `ollama` |
| `OLLAMA_MODEL` | Modelo Ollama | `qwen3:4b` |
| `OLLAMA_BASE_URL` | URL do Ollama | `http://localhost:11434` |
| `OLLAMA_NUM_CTX` | Tamanho do contexto Ollama | `8192` |
| `OPENROUTER_API_KEY` | Chave API do OpenRouter | - |
| `OPENROUTER_MODEL` | Modelo OpenRouter | `qwen/qwen3-4b` |
| `AGENT_MAX_GRAPH_STEPS` | Máximo de passos do agente | `14` |
| `RUNS_DIR` | Diretório de runs | `runs` |
