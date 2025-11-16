# Controllable RAG Agent - Technical Documentation

## Project Overview

**Repository:** Controllable-RAG-Agent
**Main Purpose:** A sophisticated deterministic graph-based autonomous agent for complex RAG (Retrieval-Augmented Generation) tasks
**Use Case:** Answering complex, multi-step questions from documents that simple semantic similarity cannot solve
**Test Dataset:** Harry Potter and the Philosopher's Stone (first book)

## What This Project Does

This is an advanced RAG system that goes far beyond simple "retrieve-and-answer" approaches. It implements a **controllable autonomous agent** with a sophisticated graph-based architecture that can:

1. **Break down complex questions** into manageable sub-tasks
2. **Plan and re-plan** dynamically as it gathers information
3. **Prevent hallucinations** through strict grounding verification
4. **Anonymize questions** to avoid LLM bias from pre-trained knowledge
5. **Execute multi-step reasoning** with chain-of-thought prompting
6. **Verify content** at every step to ensure factual accuracy

### Key Innovation

The core innovation is treating the RAG pipeline as a **deterministic state graph** where each node represents a specific operation (retrieval, planning, answering, verification) and the agent navigates through this graph based on the question complexity and available context.

## Architecture Overview

### Core Components

#### 1. **Vector Stores (Pre-built)**
- `chunks_vector_store/` - Book content split into chunks (4.3MB)
- `chapter_summaries_vector_store/` - LLM-generated chapter summaries (135KB)
- `book_quotes_vectorstore/` - Extracted quotes from the book (8.0MB)

#### 2. **Pipeline Functions** (`functions_for_pipeline.py` - 1,183 lines)
The main orchestration module containing:

**Retrieval Workflows:**
- `retrieve_context_per_question()` - Retrieves from all three vector stores
- `retrieve_chunks_context_per_question()` - Chunk-specific retrieval
- `retrieve_summaries_context_per_question()` - Summary-specific retrieval
- `retrieve_book_quotes_context_per_question()` - Quote-specific retrieval

**Content Processing:**
- `keep_only_relevant_content()` - Filters non-relevant information from retrieved docs
- `is_distilled_content_grounded_on_content()` - Verifies distilled content is grounded
- `is_relevant_content()` - Determines document relevance to query

**Question Answering:**
- `answer_question_from_context()` - Chain-of-thought reasoning to answer from context
- `is_answer_grounded_on_context()` - Hallucination detection

**Planning & Execution:**
- `anonymize_queries()` - Replaces named entities with variables
- `plan_step()` - Creates initial plan from anonymized question
- `break_down_plan_step()` - Refines plan into executable tasks
- `deanonymize_queries()` - Restores named entities to plan
- `replan_step()` - Updates plan based on new information
- `run_task_handler_chain()` - Decides which tool to use for each task
- `can_be_answered()` - Checks if original question can be answered

**LLM Chains (created via factory functions):**
- Planning chain (GPT-4o)
- Re-planning chain (GPT-4o)
- Anonymization chain (GPT-4o)
- De-anonymization chain (GPT-4o)
- Task handler chain (GPT-4o)
- Content relevance chain (GPT-4o)
- Answer generation chain (GPT-4o)
- Hallucination verification chain (GPT-4o)

#### 3. **Helper Functions** (`helper_functions.py` - 246 lines)
Utility functions for:
- Text preprocessing (`replace_t_with_space`, `replace_double_lines_with_one_line`)
- PDF processing (`split_into_chapters`)
- Quote extraction (`extract_book_quotes_as_documents`)
- Token counting (`num_tokens_from_string`)
- Text wrapping and escaping
- Similarity checking (`is_similarity_ratio_lower_than_th`)
- Ragas metric analysis (`analyse_metric_results`)
- Object serialization with dill

#### 4. **Visualization** (`simulate_agent.py` - 239 lines)
Streamlit-based real-time visualization showing:
- Dynamic graph highlighting current agent state
- Plan evolution
- Past steps tracking
- Aggregated context accumulation
- Progress through the workflow

Built with:
- Streamlit for UI
- PyVis for network graph visualization
- Real-time updates as agent progresses

#### 5. **Notebooks**
- `sophisticated_rag_agent_harry_potter.ipynb` (2,681 lines) - Complete step-by-step tutorial
- `full_graph_visualization.ipynb` (191 lines) - Graph visualization utilities

## The Agent Workflow

### Phase 1: Question Preprocessing
```
User Question → Anonymize (replace named entities) → Create Plan → De-anonymize Plan → Break Down Plan
```

**Example:**
- Input: "How did Harry defeat Quirrell?"
- Anonymized: "How did X defeat Y?"
- Plan created without LLM bias
- De-anonymized: Plan restored with actual names
- Broken down into retrievable/answerable sub-tasks

### Phase 2: Task Execution Loop
```
For each task in plan:
  ├─ Task Handler decides: retrieve or answer?
  ├─ IF RETRIEVE:
  │   ├─ Choose retriever (chunks/summaries/quotes)
  │   ├─ Retrieve relevant documents
  │   ├─ Distill relevant content
  │   ├─ Verify distillation is grounded
  │   └─ Add to aggregated context
  └─ IF ANSWER:
      ├─ Generate answer from context (with CoT)
      ├─ Verify answer is grounded
      └─ Add to aggregated context
  ↓
  Re-plan based on new context
  ↓
  Check if original question can be answered
  ↓
  IF YES → Generate final answer
  IF NO → Continue to next task
```

### Phase 3: Final Answer
```
Aggregated Context + Original Question → Chain-of-Thought Answer → Hallucination Check → Final Response
```

## What Makes This Approach Sophisticated

### 1. **Anonymization Strategy**
By replacing named entities with variables (e.g., "Harry" → "X"), the agent creates plans without relying on the LLM's pre-trained knowledge. This forces the system to retrieve actual information rather than hallucinate from training data.

### 2. **Multi-Level Retrieval**
Three different retrieval strategies:
- **Chunks**: Detailed, specific information
- **Summaries**: High-level, chapter-wide context
- **Quotes**: Exact textual evidence

### 3. **Iterative Verification**
Every generation step is verified:
- Distilled content verified against original context
- Answers verified against retrieved context
- Prevents hallucination at multiple checkpoints

### 4. **Adaptive Re-planning**
After each retrieval/answer step, the agent:
- Reviews what it learned
- Updates the remaining plan
- Checks if the question can now be answered
- Continues only if needed

### 5. **Chain-of-Thought Reasoning**
Answers include step-by-step reasoning with examples of:
- Correct reasoning
- Handling missing information
- Avoiding assumptions

## Technology Stack

### Core Framework
- **LangChain**: Orchestration, prompts, chains
- **LangGraph**: State graph implementation
- **OpenAI GPT-4o**: All LLM operations (planning, answering, verification)
- **FAISS**: Vector similarity search

### Data Processing
- **PyPDF2**: PDF parsing
- **tiktoken**: Token counting
- **pylcs**: Longest common subsequence for similarity

### Evaluation
- **Ragas**: RAG evaluation metrics
  - Answer Correctness
  - Faithfulness
  - Answer Relevancy
  - Context Recall
  - Answer Similarity

### Visualization & Interface
- **Streamlit**: Web interface
- **PyVis**: Network graph visualization

### Infrastructure
- **Docker**: Containerization
- **Python 3.11**: Runtime environment

## What's Been Accomplished

### ✅ Implemented Features

1. **Complete Graph-Based Agent**
   - 12-node state graph with conditional edges
   - Anonymization → Planning → De-anonymization → Task Execution → Re-planning loop
   - Three retrieval sub-graphs (chunks, summaries, quotes)
   - Answer sub-graph with hallucination checking

2. **Multi-Source Retrieval System**
   - Pre-built vector stores from Harry Potter book
   - Configurable top-k retrieval (k=1 for chunks/summaries, k=10 for quotes)
   - Relevance filtering and content distillation

3. **Verification Mechanisms**
   - Distilled content grounding verification
   - Answer hallucination detection
   - Relevance checking at multiple stages

4. **Real-Time Visualization**
   - Streamlit app with live graph updates
   - Progress tracking (plan, past steps, aggregated context)
   - Interactive question input

5. **Comprehensive Tutorial**
   - Step-by-step Jupyter notebook (2,681 lines)
   - Detailed explanations of each component
   - Example questions and execution traces

6. **Docker Support**
   - Complete Dockerfile with Rust installation
   - Docker Compose configuration
   - Environment variable management

7. **Evaluation Framework**
   - Ragas metrics integration
   - Metric analysis utilities
   - Comparative evaluation capabilities

### ✅ Proven Capabilities

Successfully handles complex multi-step questions like:
- "How did the protagonist defeat the villain's assistant?"
  - Requires: identifying protagonist → identifying villain → identifying assistant → finding confrontation → deducing defeat method

- "What is the class that the professor who helped the villain is teaching?"
  - Requires: identifying villain → identifying professor → finding their connection → determining taught class

## What Works Well

### Strengths

1. **Hallucination Prevention**: The multi-layer verification approach effectively prevents AI hallucinations by grounding all generated content in retrieved documents

2. **Complex Question Handling**: Successfully breaks down and solves multi-hop questions that require several reasoning steps

3. **Transparency**: The visualization and step-by-step execution makes the reasoning process completely transparent

4. **Flexibility**: Easy to swap LLM providers (OpenAI/Groq support already built in)

5. **Modularity**: Clean separation of concerns (retrieval, planning, answering, verification)

6. **Evaluation**: Built-in Ragas metrics for quantitative quality assessment

## What Hasn't Worked / Limitations

### Known Issues

1. **No Documented Failures**: The repository doesn't include discussion of:
   - Edge cases that fail
   - Questions that cannot be answered
   - Performance degradation scenarios

2. **Cost Implications**:
   - Uses GPT-4o for ALL operations (expensive at scale)
   - No documented cost per query
   - No guidance on optimizing LLM calls

3. **Scalability Concerns**:
   - Pre-built vector stores only (no ingestion pipeline shown)
   - Single-book demonstration
   - No multi-document retrieval
   - Recursion limit of 25-45 suggests potential infinite loops

4. **Limited Error Handling**:
   - Minimal exception handling in agent workflow
   - No graceful degradation
   - No timeout mechanisms beyond recursion limit

5. **Hard-Coded Configurations**:
   - Top-k values hard-coded (1 for chunks, 10 for quotes)
   - No hyperparameter tuning guidance
   - Model names hard-coded throughout

6. **Commented-Out Code**:
   - Groq integration partially commented out
   - JSON parsers commented in favor of structured outputs
   - Suggests ongoing experimentation

### Missing Features

1. **Document Ingestion**: No pipeline for processing new PDFs into vector stores
2. **Multi-Document Support**: Only works with single book
3. **Caching**: No caching of LLM responses or retrievals
4. **Async Support**: All operations are synchronous
5. **API Interface**: Only Streamlit UI, no REST API
6. **Monitoring**: No logging, metrics, or observability beyond visualization
7. **Testing**: No unit tests, integration tests, or test data

## What's Next / Potential Improvements

### High Priority

1. **Document Ingestion Pipeline**
   - Create automated pipeline for processing new PDFs
   - Vector store creation and updating
   - Support for multiple document types (not just fiction books)

2. **Performance Optimization**
   - Implement caching for repeated queries
   - Batch LLM calls where possible
   - Use cheaper models (GPT-3.5/GPT-4o-mini) for verification tasks
   - Async execution for parallel operations

3. **Error Handling & Robustness**
   - Add comprehensive exception handling
   - Implement retry logic for API failures
   - Add circuit breakers for stuck loops
   - Graceful degradation when context insufficient

4. **Configuration Management**
   - Externalize all hyperparameters to config file
   - Make models, top-k values, recursion limits configurable
   - Support for different LLM providers per task

### Medium Priority

5. **Multi-Document Support**
   - Cross-document reasoning
   - Document source attribution in answers
   - Conflicting information reconciliation

6. **Testing & Quality**
   - Unit tests for all functions
   - Integration tests for workflows
   - Benchmark dataset of questions
   - Automated evaluation suite

7. **API & Deployment**
   - REST API with FastAPI
   - Batch processing endpoint
   - Production-ready deployment configs
   - Horizontal scaling support

8. **Observability**
   - Structured logging
   - Metrics collection (latency, cost, accuracy)
   - Tracing for debugging
   - Dashboard for monitoring

### Lower Priority

9. **Advanced Features**
   - Support for tables, images in PDFs
   - Multi-modal retrieval
   - User feedback loop for improving retrievals
   - Active learning from corrections

10. **Research Extensions**
    - Experiment with other planning approaches
    - Self-RAG improvements
    - Query expansion/reformulation
    - Ensemble retrieval strategies

## Getting Started (Quick Reference)

### Without Docker
```bash
# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Add your OPENAI_API_KEY

# Run Streamlit visualization
streamlit run simulate_agent.py

# Or use the Jupyter notebook
jupyter notebook sophisticated_rag_agent_harry_potter.ipynb
```

### With Docker
```bash
# Set up environment
cp .env.example .env
# Add your OPENAI_API_KEY

# Build and run
docker-compose up --build

# Access at http://localhost:8501
```

## Key Files Reference

| File | Lines | Purpose |
|------|-------|---------|
| `functions_for_pipeline.py` | 1,183 | Core agent logic, all chains and workflows |
| `helper_functions.py` | 246 | Utilities for text processing and evaluation |
| `simulate_agent.py` | 239 | Streamlit visualization app |
| `sophisticated_rag_agent_harry_potter.ipynb` | 2,681 | Complete tutorial notebook |
| `requirements.txt` | 201 | All dependencies |
| `dockerfile` | 34 | Docker container definition |

## Technical Debt & Code Quality

### Good Practices
- ✅ Comprehensive docstrings on most functions
- ✅ Type hints with TypedDict for state
- ✅ Modular design with clear separation
- ✅ Pydantic models for LLM outputs

### Areas for Improvement
- ❌ No type hints on many functions
- ❌ Long functions (some >100 lines)
- ❌ Global state (chains created at module level)
- ❌ No input validation
- ❌ Magic numbers throughout code
- ❌ Inconsistent naming conventions

## Research Foundations

This implementation draws from several research papers:

1. **Self-RAG** (Asai et al., 2023)
   - Self-reflection and critique
   - Retrieval verification
   - Hallucination detection

2. **Plan-and-Solve Prompting** (Wang et al., 2023)
   - Multi-step planning
   - Task decomposition
   - Progressive refinement

3. **BabyAGI**
   - Task list management
   - Adaptive re-planning
   - Context accumulation

## Conclusion

This is a **production-quality research prototype** that successfully demonstrates how to build a controllable, verifiable RAG agent for complex question answering. The core architecture is sound and the implementation is comprehensive.

**Strengths**: Novel anonymization approach, robust verification, excellent transparency
**Weaknesses**: Scalability, cost efficiency, production readiness
**Best Use Case**: Educational tool, research baseline, complex document Q&A where accuracy is critical

The codebase provides an excellent foundation for building enterprise RAG systems, but would need additional work on performance, testing, and operational concerns before production deployment.

## Related Resources

- **Tutorial Video**: https://www.youtube.com/watch?v=orhV7ZMSRyM
- **Blog Post**: https://open.substack.com/pub/diamantai/p/controllable-agent-for-complex-rag
- **Author's RAG Techniques**: https://github.com/NirDiamant/RAG_Techniques
- **Author's GenAI Agents**: https://github.com/NirDiamant/GenAI_Agents

---
*Last Updated: 2025-11-16*
*Status: Active Development*
*License: Apache 2.0*
