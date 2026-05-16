# LangChain Agentic

Exploration des agents IA avec **LangChain**, **LangGraph** et **GPT-4o** — mémoire conversationnelle, outils personnalisés, sélection dynamique de modèle et exécution de code Python.

---

## Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| Agent conversationnel | Création d'agents avec `create_agent` (LangChain Agent SDK) |
| Mémoire persistante | Conservation du contexte entre les tours via `InMemorySaver` (LangGraph) |
| Outils personnalisés | Météo, infos employé, recherche web (Tavily), REPL Python |
| Sélection dynamique de modèle | Middleware pour router vers `basic_llm` ou `advanced_llm` selon l'environnement |
| Génération & exécution de code | Agent capable de générer du Python et d'en sauvegarder les résultats |

---

## Structure du projet

```
langchain_agentic/
├── sma.ipynb          # Notebook principal — tous les exemples d'agents
├── main.py            # Point d'entrée minimal
├── doc.txt            # Fichier de sortie généré par l'agent REPL
├── pyproject.toml     # Dépendances et config du projet
├── uv.lock            # Lockfile uv
└── .venv/             # Environnement virtuel
```

---

## Prérequis

- Python >= 3.14
- [uv](https://docs.astral.sh/uv/) (gestionnaire de paquets)
- Clé API **OpenAI** (`OPENAI_API_KEY`)
- Clé API **Tavily** (`TAVILY_API_KEY`) — pour la recherche web

---

## Installation

```bash
# Cloner le dépôt
git clone <url-du-repo>
cd langchain_agentic

# Installer les dépendances avec uv
uv sync
```

Créer un fichier `.env` à la racine :

```env
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
```

---

## Utilisation

Ouvrir le notebook dans Jupyter ou VS Code :

```bash
uv run jupyter notebook sma.ipynb
```

### Exemples couverts dans le notebook

**1. Agent simple**
```python
from langchain.agents import create_agent

agent = create_agent(
    model="openai:gpt-4o",
    tools=[],
    system_prompt="you are a helpful assistant"
)
resp = agent.invoke({"messages": [{"role": "user", "content": "Bonjour !"}]})
```

**2. Agent avec mémoire (conversation persistante)**
```python
from langgraph.checkpoint.memory import InMemorySaver

memory = InMemorySaver()
agent = create_agent(
    model="openai:gpt-4o",
    system_prompt="you are a helpful assistant",
    checkpointer=memory
)
config = {"configurable": {"thread_id": 1}}
# L'agent se souvient du contexte entre les appels avec le même thread_id
```

**3. Agent avec outils**
```python
from langchain.tools import tool

@tool
def get_weather(city: str):
    """Get the weather of the given city"""
    return {"city": city, "temperature": 23, "humidity": 80}

agent = create_agent(
    model="openai:gpt-4o",
    tools=[get_weather],
    system_prompt="Answer using the provided tools"
)
```

**4. Sélection dynamique de modèle**
```python
from langchain.agents.middleware import wrap_model_call

@wrap_model_call
def dynamic_model_selection(request, handler):
    model = basic_llm if request.runtime.context.get("env") == "test" else advanced_llm
    return handler(request.override(model=model))
```

**5. Agent REPL Python**
```python
from langchain_experimental.tools.python.tool import PythonREPLTool

agent = create_agent(
    model="openai:gpt-4o",
    tools=[PythonREPLTool(sanitize_input=False)],
    system_prompt="Génère et exécute du code Python, place le code et le résultat dans doc.txt"
)
```

---

## Dépendances principales

| Package | Version | Rôle |
|---|---|---|
| `langchain` | >=1.2.13 | Framework principal |
| `langchain-openai` | >=1.1.12 | Intégration GPT-4o |
| `langchain-experimental` | >=0.4.1 | REPL Python et outils avancés |
| `langchain-tavily` | >=0.2.17 | Recherche web |
| `langchain-ollama` | >=1.0.1 | Modèles locaux (Ollama) |
| `python-dotenv` | >=1.2.2 | Gestion des variables d'environnement |

---

## Auteur

**AKE Ivan Junior** — HESTIM
