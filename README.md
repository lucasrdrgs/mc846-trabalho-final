# Trabalho Final - MC846

## Grupo

- Lucas Rodrigues Pimentel (252615)
- Marcelo de Souza Corumba de Campos (236730)

## Problema abordado

Dados de telemarketing para prever se um possível cliente vai assinar um depósito a prazo com base em informações pessoais socioeconômicas.

## Como executar de ponta a ponta

1. Instale `uv` se ainda não tiver
2. Crie um ambiente virtual com `uv venv`
3. Ative o ambiente virtual com `source .venv/bin/activate`
4. Execute `uv sync` para instalar as dependências
5. Execute o único arquivo de código fonte do projeto: `uv run papermill TrabalhoFinal.ipynb /dev/null --log-output`

>[!CAUTION]
>Algumas cells do notebook demoram um pouco mais que outras para executar! A que fitta os modelos é a maior ofensora.

### TL;DR

Alternativamente execute isso aqui que é mais fácil.

```sh
uv venv && source .venv/bin/activate && uv sync && uv run papermill TrabalhoFinal.ipynb /dev/null --log-output
```
