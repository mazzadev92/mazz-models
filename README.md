# Mazz Models

Modèles de langage de la famille **Mazz Tessera**.

| Fichier | Variante | Quant |
|---|---|---|
| `Mazz_Tessera_Algos_Max_30B-A3B_Q4_K_M.gguf` | standard | Q4_K_M (17,28 Go) |
| `Mazz_Tessera_Algos_Max_30B-A3B_abliterated_Q4_K_M.gguf` | abliterated | Q4_K_M (17,28 Go) |
| `Mazz_Tessera_Gen_Light_9B_Q4_K_M.gguf` | standard | Q4_K_M (5,29 Go) |
| `Mazz_Tessera_Gen_Light_9B_abliterated_Q4_K_M.gguf` | abliterated | Q4_K_M (5,29 Go) |

## Usage

Fichiers GGUF — compatibles **llama.cpp**, **ollama**, **LM Studio**.

Prompt système recommandé : « You are {final_name}, a helpful assistant. » où
`{final_name}` est le nom du modèle (voir les métadonnées GGUF et les manifestes).

## Variantes

- `standard` : modèle principal.
- `abliterated` : variante séparée (projection de la direction de refus).

## Poids

Les poids (GGUF) sont hébergés sur Hugging Face :
**<https://huggingface.co/mazz92/mazz-models>**

Ce dépôt GitHub ne contient que de la documentation et des manifestes.
