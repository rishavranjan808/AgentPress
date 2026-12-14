# AgentPress

**A multi-agent research and content generation pipeline powered by YouTube knowledge extraction.**

AgentPress uses CrewAI and OpenAI GPT-4 to transform educational YouTube content into structured technical articles.

A specialised Research Agent retrieves and analyses relevant video content, then passes its findings to a Writer Agent that produces a coherent article on topics across AI, Machine Learning, Data Science, and related fields.

> YouTube knowledge in. Structured research. Technical articles out.

## What it does

- **Topic-driven research:** Accepts a subject and searches relevant educational YouTube content.
- **Knowledge extraction:** Uses YouTube search tools to gather information from videos associated with the configured channel.
- **Research orchestration:** Assigns content discovery and analysis to a dedicated Research Agent.
- **Article generation:** Passes research findings to a Writer Agent for structured technical content generation.
- **Sequential execution:** Coordinates research and writing tasks through CrewAI.
- **Agent memory and caching:** Uses CrewAI memory and caching capabilities during execution.

## Architecture

```mermaid id="agentpress01"
flowchart TD
    A([User Topic]) --> B[Research Task]
    B --> C[Blog Researcher Agent]
    C --> D[YouTube Search Tool]
    D --> E[Video Knowledge Extraction]
    E --> F[Research Findings]
    F --> G[Blog Writer Agent]
    G --> H[Article Generation]
    H --> I([Final Technical Article])
```

## Agent Configuration

| Agent | Responsibility | Capabilities |
|---|---|---|
| Blog Researcher | Discover and analyse relevant YouTube content | Tool access, memory, delegation |
| Blog Writer | Convert research findings into technical articles | Contextual input, memory, content generation |

## Execution Workflow

| Stage | Implementation |
|---|---|
| Input | User-provided research topic |
| Research | CrewAI Research Agent |
| Knowledge retrieval | YouTube search tool |
| Information processing | Video content analysis and insight extraction |
| Content generation | CrewAI Writer Agent |
| Orchestration | CrewAI sequential process |
| LLM inference | OpenAI GPT-4 |

## Example

**Input**

```text
AI vs ML vs DL vs Data Science
```

**Workflow**

```text
Research topic
      ↓
Search educational YouTube content
      ↓
Extract relevant information
      ↓
Organise research findings
      ↓
Generate technical article
```

**Output**

A structured article covering:

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Data Science
- Relationships and differences
- Applications and examples

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Python |
| LLM | OpenAI GPT-4 |
| Agent orchestration | CrewAI |
| Agent components | CrewAI Agents, Tasks, Process |
| Knowledge retrieval | YouTube search tools |
| Memory and caching | CrewAI |
| Configuration | Python dotenv |

## Project Structure

```text
AgentPress/
│
├── agents.py
│   Researcher and Writer agent definitions
│
├── tasks.py
│   Research and article-generation tasks
│
├── tools.py
│   YouTube search and knowledge retrieval tools
│
├── crew.py
│   Agent configuration and sequential orchestration
│
├── requirements.txt
└── README.md
```

## Running Locally

**Requirements:** Python, OpenAI API key, and internet access.

```bash
git clone https://github.com/yourusername/agentic-ai-research-assistant.git
cd agentic-ai-research-assistant

python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key
```

Launch:

```bash
python crew.py
```

## Engineering Considerations

- **Role separation:** Research and writing are handled by separate agents with distinct responsibilities.
- **Sequential orchestration:** The Writer Agent receives the Research Agent's output as its task context.
- **External knowledge integration:** YouTube search tools provide source material beyond the LLM's internal knowledge.
- **Execution efficiency:** CrewAI caching and memory are enabled to support repeated and context-aware execution.
- **Configurable workflow:** Agent roles, task descriptions, tools, and execution settings are maintained in separate modules.

## Limitations and Next Steps

AgentPress is a prototype focused on multi-agent research and content generation.

Potential improvements include:

- Dynamic YouTube channel selection.
- Support for multiple channels and broader source discovery.
- Web search and additional research sources.
- Source citations and claim-level verification.
- RAG-based knowledge storage and retrieval.
- Article quality and factual consistency evaluation.
- Streamlit interface for interactive topic submission.
- PDF export, LinkedIn posts, and newsletter generation.
- Multilingual article generation.

## Current Constraints

- YouTube research is configured around a specific channel (`@krishnaik06`).
- Requires an OpenAI API key.
- Research quality depends on source availability and extracted content.
- Generated articles may contain unsupported claims and require factual review.
