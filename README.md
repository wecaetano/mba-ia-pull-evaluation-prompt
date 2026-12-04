# Pull, Otimização e Avaliação de Prompts com LangChain e LangSmith

Projeto do desafio do módulo **Prompt Engineering** do MBA em Engenharia de Software com IA (Full Cycle).

O software:

1. Faz **pull** do prompt de baixa qualidade `leonanluppi/bug_to_user_story_v1` do LangSmith Prompt Hub;
2. Refatora o prompt aplicando técnicas de Prompt Engineering (`prompts/bug_to_user_story_v2.yml`);
3. Faz **push** da versão otimizada para o Hub (`desafio-mba-wecaetano/bug_to_user_story_v2`, público);
4. **Avalia** o prompt contra um dataset de 15 bugs com 5 métricas (Helpfulness, Correctness, F1-Score, Clarity, Precision), exigindo nota ≥ 0.8 em todas.

O prompt recebe um relato de bug e devolve uma User Story no formato *"Como um..., eu quero..., para que..."*, com critérios de aceitação em Dado/Quando/Então.

---

## Técnicas Aplicadas (Fase 2)

Foram usadas duas técnicas, listadas em `techniques_applied` no YAML.

### 1. Role Prompting

**Por quê:** "você é um assistente". Definir uma persona ajuda a acertar o vocabulário, o nível de detalhe e o tom.

**Como foi aplicada:**

```text
Você é uma Product Manager sênior, especialista em transformar relatos de bugs
em User Stories claras e testáveis para o time de desenvolvimento.
```

A persona é reforçada por regras de comportamento coerentes com o papel

### 2. Few-shot Learning

**Por quê:** Dar exemplos claros ajuda o modelo a seguir o padrão.

**Como foi aplicada:** dois exemplos, escolhidos para cobrir os dois tipos de relato mais comuns:

| Exemplo | Tipo | O que ensina |
|---|---|---|
| Campo de email aceita texto sem @ | Simples, sem causa técnica | Entregar só história + critérios, sem deduzir causas |
| Relatório de vendas lento (coluna sem índice) | Médio, com causa, números e impacto | Acrescentar "Critérios Técnicos" e "Contexto Técnico" usando os dados do relato |

### Demais requisitos do prompt otimizado

- **Instruções claras e regras explícitas:** formato de saída definido e lista de regras (não inventar fatos, preservar detalhes do relato, critérios testáveis).
- **Edge cases:** relato vago ou muito curto, bug de segurança, bug de plataforma específica (iOS, Android, Safari), problema de backend sem usuário final, relato com valores/cálculos e relato com vários problemas.
- **System vs User Prompt:** regras, formato e exemplos ficam no *system prompt*; o *user prompt* contém apenas o relato (`{bug_report}`). No v1 o relato aparecia duplicado nos dois.

---

## Resultados Finais

### Links no LangSmith

- **Prompt publicado:** `desafio-mba-wecaetano/bug_to_user_story_v2`
- **Dataset de avaliação (público, com os experimentos):** https://smith.langchain.com/public/73ed84e6-5209-45ef-a67a-8c0c81d6d1a7/d

### Screenshots

**Comparação dos 3 experimentos (uma iteração cada) com as médias das 5 métricas:**

![Experimentos](docs/evidencias/experimentos.jpg)

**Iteração final: notas por exemplo, todas as médias ≥ 0.8:**

![Iteração final](docs/evidencias/iteracao-final.jpg)

**Dataset de avaliação com os 15 exemplos:**

![Dataset](docs/evidencias/dataset-exemplos.jpg)

**Tracing detalhado de 3 exemplos:**

1. Checkout com múltiplas falhas (complexo): chamada ao `gpt-4.1` com system prompt, relato, tempo e custo

   ![Trace checkout](docs/evidencias/trace-1-checkout.jpg)

2. Layout quebrado no iOS (simples): notas, entrada, resposta gerada e referência

   ![Trace iOS](docs/evidencias/trace-2-ios.jpg)

3. App Android travando (médio): notas, relato e resposta com critérios técnicos

   ![Trace Android](docs/evidencias/trace-3-android.jpg)

### Evolução das iterações

Modelo de resposta e de avaliação: `gpt-4.1` (OpenAI), `temperature=0`.

| Métrica | Iter. 1 | Iter. 2 | Iter. 3 (final) |
|---|---|---|---|
| Helpfulness | 0.87 | 0.90 | **0.91** |
| Correctness | 0.88 | 0.91 | **0.91** |
| F1-Score | 0.86 | 0.89 | **0.89** |
| Clarity | 0.84 | 0.87 | **0.89** |
| Precision | 0.90 | 0.93 | **0.93** |
| **Média** | 0.8708 | 0.8994 | **0.9056** |

**Iteração 1: versão inicial.** A análise dos comentários do avaliador mostrou um padrão: nenhuma alucinação, porém respostas conservadoras demais. Faltavam critérios técnicos de correção e critérios complementares que o bug implica.

**Iteração 2: critérios técnicos e complementares.** Solicitei um bloco Critérios Técnicos com a correção indicada pela causa e critérios. Também deixei explícito que boas práticas podem ser sugeridas, desde que sem inventar fatos. Todas as métricas subiram. Porém passou a inventar uma causa até quando o relato não trazia nenhuma causa e o Precision caiu.

**Iteração 3 (final): separar relato simples de relato técnico.** Após solciitar relatos curtos o modelo passou a escrever somente a história, sem inventar causa. E se o modelo tiver detalhes técnicos passa a incluir a parte técnica e caso possua valores passa a mostrar um exemplo de cálculo.

### Comparação v1 x v2

| Aspecto | v1 | v2 |
|---|---|---|
| Persona | "assistente" genérico | Product Manager sênior |
| Formato | não definido | História + Dado/Quando/Então + blocos técnicos condicionais |
| Exemplos | nenhum | 2 exemplos (simples e médio) |
| Regras | nenhuma | não inventar fatos, preservar detalhes, critérios testáveis |
| Edge cases | nenhum | relato vago, segurança, plataforma, backend, cálculos, múltiplos problemas |
| System x User | `{bug_report}` duplicado nos dois | regras no system, relato só no user |
| Metadados | tags | tags + `techniques_applied` |

---

## Como Executar

### Pré-requisitos

- Python 3.10+
- Conta no [LangSmith](https://smith.langchain.com) com API Key (*Personal Access Token*) e **handle público** criado (em *Prompts*, abra um prompt → três pontinhos → *Make Public* → *Choose your public handle*)
- API Key da OpenAI ou do Google Gemini

### Instalação

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configuração

Copie o `.env.example` para `.env` e preencha:

```env
LANGSMITH_API_KEY=...
LANGSMITH_PROJECT=mba-ia-pull-evaluation-prompt
USERNAME_LANGSMITH_HUB=<seu-handle>
OPENAI_API_KEY=...
LLM_PROVIDER=openai
LLM_MODEL=gpt-4.1
EVAL_MODEL=gpt-4.1
```

> O `evaluate.py` usa `temperature=0`. Modelos de raciocínio mais recentes aceitam apenas a temperatura padrão e retornam erro 400. Por isso foi usado o `gpt-4.1`.

### Execução por fase

```bash
# 1. Pull do prompt inicial -> prompts/bug_to_user_story_v1.yml
python src/pull_prompts.py

# 2. Edite prompts/bug_to_user_story_v2.yml

# 3. Push do prompt otimizado (público) -> <handle>/bug_to_user_story_v2
python src/push_prompts.py

# 4. Avaliação (cria um experimento no LangSmith e imprime o link)
python src/evaluate.py

# 5. Testes de validação do prompt
pytest tests/test_prompts.py -v
```

Para gerar o link público do dataset (com os experimentos):

```python
from langsmith import Client
print(Client().share_dataset(dataset_name="mba-ia-pull-evaluation-prompt-eval")["url"])
```

### Estrutura

```text
prompts/
  bug_to_user_story_v1.yml   # prompt original (pull do Hub)
  bug_to_user_story_v2.yml   # prompt otimizado
datasets/bug_to_user_story.jsonl
src/
  pull_prompts.py            # pull do Hub
  push_prompts.py            # validação + push público com metadados
  evaluate.py, metrics.py, utils.py   # fornecidos pelo desafio
tests/test_prompts.py        # 6 testes de validação
```
