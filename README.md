# NewsFlow-AI

### A Deterministically Orchestrated Multi-Agent AI News Pipeline

NewsFlow-AI is a Python-based, multi-stage AI application designed for automated news aggregation, ranking, deduplication, article retrieval, and summarization using a map-reduce-inspired architecture.

The application combines deterministic Python orchestration with large language model (LLM) reasoning, multiprocessing, multithreading, checkpointing, and interactive graphical visualization to generate a consolidated daily news briefing.

Rather than relying on a single autonomous AI agent to execute an entire workflow, NewsFlow-AI divides complex operations into smaller, independently managed computational tasks.

---

## System Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/mjtiv/NewsFlow-AI/main/Images/FlowDiagram_AI_FULL_Process.png" alt="NewsFlow-AI System Architecture" width="500" />
</p>

The architecture draws inspiration from parallel computing, high-performance computing (HPC), and map-reduce computational frameworks.

Python manages the execution workflow, data structures, task distribution, file management, and checkpointing, while AI models perform targeted tasks requiring semantic reasoning.

This hybrid architecture separates deterministic computational operations from probabilistic AI-generated decisions.

---

## Key Features

- Multi-source news aggregation
- Deterministic Python-based AI orchestration
- Map-reduce-inspired computational architecture
- Multiprocessing for independent news website analysis
- Multithreading for parallel article summarization
- AI-powered headline ranking
- Semantic identification of duplicate news events
- Cross-source news aggregation
- Index-based article identification
- Deterministic sliding-window text filtering
- JSON-based checkpointing
- Timestamped execution directories
- Configurable stage re-execution
- Optional automated workspace cleanup
- Failed-article exception handling
- Interactive Tkinter graphical user interface
- Clickable headlines linking to original publications
- Low observed AI API execution costs

---

## Supported News Sources

The initial implementation retrieves news from four major
international news organizations:

| News Source | Website |
|---|---|
| BBC News | https://www.bbc.com/news |
| CNN | https://www.cnn.com |
| Fox News | https://www.foxnews.com |
| Al Jazeera | https://www.aljazeera.com |

The source list can be modified within the main Python
function to accommodate additional news websites.

Compatibility with additional websites may vary depending
on their HTML structure and content accessibility.

---

## Computational Workflow

NewsFlow-AI is divided into six execution stages.

### Stage 1 — Parallel News Extraction and AI Ranking

Each news website is assigned to an independent
multiprocessing worker.

Each worker performs the following operations:

1. Retrieves the news website.
2. Parses the HTML using BeautifulSoup.
3. Removes selected navigation and non-content elements.
4. Extracts candidate headlines and corresponding hyperlinks.
5. Applies minimum word-count filtering.
6. Excludes recognized live news coverage.
7. Assigns integer indices to candidate headlines.
8. Sends indexed headlines to an AI model for ranking.
9. Returns the ranked article indices.
10. Saves intermediate results to the execution directory.

By default, four independent processes analyze four news
websites concurrently.

Each website contributes up to ten ranked news articles.

### Stage 2 — Deterministic Pooling

Results from the independent website workers are merged
into a centralized article dictionary and master headline
list.

Each pooled article contains:

- Unique integer index
- Original extracted headline
- News source
- Original article hyperlink

With four news sources and ten articles per source,
the default configuration produces a maximum of
40 pooled candidate articles.

This stage is performed entirely through deterministic
Python operations and does not require an AI API call.

### Stage 3 — AI Reduction and Deduplication

The pooled candidate headlines are submitted to an AI
model for global ranking and semantic reduction.

The AI model is instructed to:

- Identify articles describing the same underlying event.
- Select representative articles for duplicate events.
- Prioritize significant national and international news.
- Encourage diversity across news categories.
- Consider geopolitical, economic, legal, humanitarian,
  scientific, and societal importance.
- Return the original integer indices in ranked order.

The default configuration requests ten distinct news events.

The AI model returns indices rather than rewritten headlines,
allowing Python to retrieve the original article information
from the master dictionary.

### Stage 4 — Parallel Article Retrieval and Summarization

The final ranked articles are distributed to independent
article workers using Python's ThreadPoolExecutor.

Each worker:

1. Retrieves the original article webpage.
2. Saves the raw HTML.
3. Extracts the webpage text.
4. Applies deterministic sliding-window text filtering.
5. Submits the filtered article text to an AI model.
6. Requests a concise, informative article summary.
7. Saves an individual JSON summary checkpoint.
8. Returns the original article metadata and generated summary.

The default configuration supports up to ten concurrent
article workers.

Multithreading is used at this stage because webpage
retrieval and AI API requests are primarily I/O-bound
operations.

The completed results are collected in their original
ranked order and saved to a combined JSON checkpoint.

### Stage 5 — Automated Workspace Cleanup

Automated workspace cleanup is enabled by default
to minimize unnecessary retention of retrieved
third-party content.

After article processing and result collection are
completed, the application removes the timestamped
execution directory before launching the graphical
user interface.

Cleanup occurs regardless of individual article
summarization failures, provided Stage 5 is reached.

The final article metadata and summaries remain
available in memory for graphical visualization.

Users can disable automated cleanup to preserve
intermediate files and checkpoints for debugging,
benchmarking, and potential re-execution.

Unexpected program termination before Stage 5 may
leave execution directories that require manual removal.

### Stage 6 — Interactive GUI Visualization

The final ranked news briefing is displayed in a
standalone Tkinter graphical user interface.

The interface includes:

- Application name and version number
- Ranked news headlines
- Source attribution
- AI-generated article summaries
- Scrollable content
- Clickable hyperlinks

Clicking a headline opens the original article in the
user's default web browser.

The graphical interface operates independently of
the execution directory, allowing temporary files
to be removed before visualization.

---

## Example Program Output

![Example AI Daily News Briefing](Images/Example_Program_Output_I.png)

The graphical interface consolidates the selected news
articles into a single scrollable daily briefing.

Users can review summaries and navigate directly to the
original publications for additional information.

---

## Parallel Execution

![Parallel Program Execution](Images/Running_BASH_Double_Click.png)

NewsFlow-AI uses two complementary parallel computing
strategies:

| Computational Stage | Execution Strategy |
|---|---|
| Website retrieval and headline ranking | Multiprocessing |
| Article pooling | Deterministic Python |
| Global ranking and semantic reduction | AI API |
| Article retrieval and summarization | Multithreading |
| Result collection | Deterministic Python |
| GUI visualization | Tkinter |

Independent website workers perform the initial map
operations.

Their results are subsequently pooled and reduced into
a consolidated ranked list.

A second parallel processing stage distributes individual
articles for retrieval and summarization before collecting
the results into the final news briefing.

This architecture demonstrates how traditional parallel
computing techniques can be adapted to modern AI workflows.

---

## Deterministic AI Orchestration

A central design principle of NewsFlow-AI is that the
AI model should perform targeted reasoning tasks rather
than independently control the entire application.

### Python-Controlled Operations

- Workflow execution
- Task distribution
- Website retrieval
- HTML parsing
- Text filtering
- Article indexing
- Dictionary management
- Result collection
- Checkpoint creation
- Directory management
- GUI visualization
- Workspace cleanup

### AI-Controlled Operations

- News importance assessment
- Headline ranking
- Semantic duplicate-event identification
- Global news prioritization
- Article summarization

The AI model is treated as a specialized computational
worker within a Python-controlled execution framework.

This approach is intended to improve traceability,
maintainability, cost efficiency, and execution control
while limiting unnecessary AI interactions.

Deterministic orchestration does not imply that AI-generated
rankings or summaries are themselves deterministic.

---

## Index-Based AI Data Management

Rather than requesting that the AI model reproduce
headlines and hyperlinks, NewsFlow-AI assigns integer
indices to candidate articles.

An example AI ranking response is:

```json
{
    "ranked_ids": [5, 2, 8]
}
```

Python uses these indices to retrieve the corresponding
article information from its existing data structures.

This design reduces unnecessary token usage and helps
prevent unintended modification of original extracted
headlines and hyperlinks.

Comprehensive validation of AI-returned indices remains
an opportunity for future development.

---

## Sliding-Window Article Text Filtering

News webpages frequently contain substantial amounts
of unrelated content, including:

- Navigation menus
- Advertisements
- Recommended articles
- Website headers and footers
- Subscription notices
- Other non-article text

NewsFlow-AI applies a deterministic text-filtering
algorithm before submitting article content to the
AI model.

The algorithm:

1. Removes empty lines.
2. Identifies lines containing more than five words.
3. Automatically retains those longer lines.
4. Examines shorter lines using a centered five-line
   sliding window.
5. Retains shorter lines when at least three lines
   within the window satisfy the original word-count
   criterion.

This approach attempts to preserve meaningful article
context, including shorter text fragments embedded
within longer passages.

The AI summarization stage is subsequently instructed
to ignore remaining unrelated webpage content.

The filter is a general-purpose heuristic rather than
a publisher-specific article extraction engine.

---

## Timestamped Execution Directories

![Timestamped Execution Directories](Images/Example_Output_Folder.png)

Each new execution automatically creates an isolated
directory using the current date and time.

The following example demonstrates retained execution
directories when automated cleanup is disabled:

```text
runs/
├── 2026-12-20_21-48-46_066122/
└── 2026-12-20_21-51-23_875422/
```

Timestamped execution directories provide:

- Separation of independent news retrieval sessions
- Reduced risk of stale checkpoint reuse
- Reduced filename collisions
- Intermediate result inspection
- Historical execution records when cleanup is disabled
- Debugging and benchmarking support
- Simplified workspace cleanup

All generated files are stored within the corresponding
execution directory.

By default, automated cleanup is enabled:

```python
cleanup_mode = True
```

The timestamped execution directory is automatically
deleted before the graphical interface is launched.

To retain execution directories, intermediate files,
and checkpoints for debugging or benchmarking, set:

```python
cleanup_mode = False
```

Unexpected program termination before the cleanup
stage may leave temporary execution directories
that require manual removal.

---

## Checkpointing and Intermediate Files

NewsFlow-AI stores intermediate computational results
using JSON checkpoints and text files.

An example execution directory may contain:

```text
runs/
└── YYYY-MM-DD_HH-MM-SS_microseconds/
    ├── bbc_titles.txt
    ├── bbc_dictionary.txt
    ├── bbc_ranked_ids.txt
    ├── cnn_titles.txt
    ├── cnn_dictionary.txt
    ├── cnn_ranked_ids.txt
    ├── foxnews_titles.txt
    ├── foxnews_dictionary.txt
    ├── foxnews_ranked_ids.txt
    ├── aljazeera_titles.txt
    ├── aljazeera_dictionary.txt
    ├── aljazeera_ranked_ids.txt
    ├── stage_1_website_results.json
    ├── stage_2_reduction_results.json
    ├── stage_2_ranked_articles.txt
    ├── article_5_raw_html.txt
    ├── article_5_raw_text.txt
    ├── article_5_filtered_text.txt
    ├── article_5_summary.json
    ├── ...
    └── stage_4_article_summaries.json
```

Checkpointing allows previously generated stage results
to be reused when explicitly resuming an existing
execution directory.

The combined summary checkpoint is checked against
the currently selected article indices, headlines,
and hyperlinks before reuse.

Individual article checkpoints are retained for inspection
and future recovery enhancements when automated cleanup
is disabled.

---

## Installation

### Prerequisites

- Python 3.10 or a compatible later version
- Internet connection
- OpenAI API account and API key
- Access to the configured OpenAI API model
- Tkinter-compatible desktop environment

The application was initially developed and tested
using Python 3.10 on Windows.

### Step 1 — Clone the Repository

```bash
git clone https://github.com/mjtiv/NewsFlow-AI.git
cd NewsFlow-AI
```

Alternatively, download the repository as a ZIP file
and extract it to a local directory.

### Step 2 — Install Python Dependencies

```bash
python -m pip install -r requirements.txt
```

The external Python dependencies are:

```text
requests
beautifulsoup4
python-dotenv
openai
```

Tkinter is included with many standard Python
installations.

Some Linux distributions may require Tkinter to be
installed separately.

### Step 3 — Configure the OpenAI API Key

Create a file named `.env` in the same directory
as `NewsFlow-AI.py`.

Add the following:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Replace the placeholder with your own OpenAI API key.

Never publish, commit, or distribute your API key
or `.env` file.

OpenAI API usage is billed separately from ChatGPT
subscriptions.

### Step 4 — Execute the Program

Run the application from a terminal:

```bash
python NewsFlow-AI.py
```

On Windows, the application can also be launched
by double-clicking `NewsFlow-AI.py` when Python
file associations are correctly configured.

The program will execute the computational pipeline
and display the resulting news briefing in a
standalone graphical window.

---

## AI Model Configuration

The initial implementation uses the following
OpenAI API configuration:

```python
model="gpt-6.2-sol"
reasoning_effort="medium"
```

The model is configured within the three AI functions:

```python
ai_rank_titles()
ai_reduce_titles()
ai_summarize_article()
```

Users may modify the model configuration based on
API availability, performance requirements, and
execution costs.

Alternative models must support the API parameters
used by the corresponding functions.

---

## Program Configuration

The primary execution parameters are located
within the `main()` function.

### News Selection

```python
min_words = 5
top_n = 10
```

| Parameter | Description |
|---|---|
| `min_words` | Candidate headlines must contain more than this number of words |
| `top_n` | Requested number of ranked articles per source and final news briefing |

The `top_n` parameter controls the requested article
count throughout the ranking and reduction pipeline.

The actual number of articles may vary depending
on available content and AI responses.

### News Sources

```python
news_site_list = [
    "https://www.bbc.com/news",
    "https://www.cnn.com",
    "https://www.foxnews.com",
    "https://www.aljazeera.com"
]
```

The news source list can be modified to experiment
with different publications.

The initial multiprocessing pool is configured
for four worker processes.

### Execution Parameters

```python
rerun_map = True
rerun_reduce = True
rerun_summarization = True

summary_workers = 10

cleanup_mode = True
resume_directory = None

show_gui = True
```

| Parameter | Description |
|---|---|
| `rerun_map` | Force website retrieval and initial AI ranking |
| `rerun_reduce` | Force global AI ranking and reduction |
| `rerun_summarization` | Force article retrieval and summarization |
| `summary_workers` | Maximum number of concurrent article workers |
| `cleanup_mode` | Delete the execution directory before GUI visualization |
| `resume_directory` | Specify an existing execution directory |
| `show_gui` | Enable or disable graphical visualization |

---

## Resuming a Previous Execution

To reuse an existing execution directory, modify
the configuration within `main()`.

For example:

```python
resume_directory = (
    "runs/2026-12-20_21-51-23_875422"
)

rerun_map = False
rerun_reduce = False
rerun_summarization = False

cleanup_mode = False
show_gui = True
```

The program will attempt to load the existing
checkpoints rather than repeat completed stages.

Run this example from the repository directory,
or provide an absolute path to the desired
execution directory.

Missing checkpoints or relevant upstream
re-execution will trigger additional processing.

If the news source list, article count, ranking
criteria, or AI configuration changes, the
appropriate checkpoints should be regenerated.

To start a completely new news briefing, use:

```python
resume_directory = None
```

---

## Automated Cleanup Mode

Automated cleanup is enabled by default:

```python
cleanup_mode = True
```

The cleanup function is restricted to individual
directories directly beneath the application's
`runs/` directory.

Cleanup occurs after article processing and before
graphical interface visualization, regardless of
individual article summarization failures.

When cleanup is enabled, the entire execution
directory is removed, including its checkpoints,
retrieved article content, and generated files.

The final article summaries and metadata remain
available in memory for graphical visualization.

For development, benchmarking, or troubleshooting,
automated cleanup can be disabled:

```python
cleanup_mode = False
```

Unexpected program termination before Stage 5 may
leave execution directories that require manual removal.

---

## Estimated AI API Execution Costs

One of the primary design objectives of NewsFlow-AI
is to minimize unnecessary AI API interactions.

With the default configuration, a fresh execution
typically requires:

| AI Operation | API Calls |
|---|---:|
| Independent website headline ranking | 4 |
| Global AI ranking and reduction | 1 |
| Individual article summarization | 10 |
| **Total** | **15** |

During initial development and testing, the
observed estimated AI API cost was approximately:

**$0.05–$0.10 USD per complete execution.**

Illustrative operating costs:

| Usage Frequency | Estimated Monthly Cost |
|---|---:|
| Once daily | $1.50–$3.00 |
| Twice daily | $3.00–$6.00 |
| Four times daily | $6.00–$12.00 |

These estimates assume a 30-day month and
consistent per-execution costs.

Actual costs will vary depending on:

- AI model pricing
- Number of news sources
- Number of candidate headlines
- Number of selected articles
- Article length
- Reasoning token consumption
- Checkpoint reuse
- API retries

These figures are preliminary development
observations rather than a formal cost benchmark.

---

## Engineering and Computational Concepts

NewsFlow-AI demonstrates the integration of
traditional computational techniques with
modern large language model applications.

Concepts demonstrated include:

- Deterministic workflow orchestration
- Multi-agent AI task distribution
- Map-reduce-inspired architecture
- Parallel computing
- Multiprocessing
- Multithreading
- I/O-bound computational workloads
- Structured AI responses
- Index-based data management
- Semantic information reduction
- Deterministic text preprocessing
- Checkpoint-based execution
- Exception handling
- Execution workspace isolation
- Graphical user interface development

Although the current application focuses on news
aggregation, the underlying orchestration concepts
may be adapted to other information-processing
workflows.

Potential applications include:

- Scientific literature aggregation
- Biomedical information retrieval
- Legal and regulatory monitoring
- Patent literature analysis
- Financial news monitoring
- Competitive intelligence
- Research data summarization
- Automated information discovery

These are potential extensions of the architecture,
not currently implemented application features.

---

## Repository Structure

```text
NewsFlow-AI/
├── Images/
│   ├── Example_Output_Folder.png
│   ├── Example_Program_Output_I.png
│   ├── FlowDiagram_AI_Process.png
│   └── Running_BASH_Double_Click.png
├── .gitignore
├── LICENSE
├── NewsFlow-AI.py
├── README.md
└── requirements.txt
```

The following files and directories are created
or configured locally and should not be committed
to the public repository:

```text
.env
runs/
__pycache__/
```

---

## Current Release and Future Development

The initial public release represents a functional
proof of concept for deterministic multi-agent
AI orchestration.

Potential future enhancements include:

- Expanded news source compatibility
- Improved headline and article extraction
- Comprehensive AI output validation
- Selective failed-article retry
- Individual article checkpoint recovery
- Structured execution logging
- Automated runtime benchmarking
- API token and cost tracking
- Configurable AI model selection
- Dynamic worker allocation
- Enhanced graphical visualization
- Historical news comparison
- Automated scheduled execution
- Alternative LLM provider integration

The initial release prioritizes a functional,
understandable, and extensible computational
architecture over production-scale complexity.

---

## Limitations and Responsible Use

NewsFlow-AI is an experimental software application
and educational demonstration of AI orchestration.

AI-generated rankings and summaries may contain
inaccuracies, omissions, or unintended biases.

News importance is subjective, and the application
does not guarantee political neutrality, complete
news coverage, or factual accuracy.

Website structures, access restrictions, and
publisher policies may change over time.

Users should:

- Verify important information against original sources.
- Respect publisher copyright and terms of service.
- Respect website access restrictions and rate limits.
- Avoid unauthorized redistribution of scraped content.
- Protect API credentials.
- Review API costs associated with their configuration.

NewsFlow-AI retrieves and processes article content
available through publisher webpages to generate
concise AI-powered news summaries.

The graphical interface displays summaries rather than
complete articles and provides direct hyperlinks to
the original publications.

Users wishing to read the complete original article
are directed to the publisher's website, where
applicable subscription and access requirements apply.

The application is intended as a news discovery and
briefing tool rather than a replacement for original
journalism or publisher subscriptions.

Users are responsible for ensuring that their use of
the software complies with applicable copyright laws,
publisher terms of service, and access restrictions.

NewsFlow-AI is not affiliated with, endorsed by,
or sponsored by any of the news organizations
referenced in the application.

The software license does not grant rights to
third-party news content.

---

## License

NewsFlow-AI is released under the MIT License.

See the [LICENSE](LICENSE) file for additional
information.

---

### Reporting Issues and Concerns

Feedback from users, developers, publishers, and other
interested parties is welcomed.

If any technical issues, copyright concerns, content
access concerns, or other legitimate issues are
identified, please report them through the GitHub
Issues section of this repository.

The project maintainer is committed to reviewing
reported concerns in a timely manner and making
appropriate corrections, modifications, or removals
where warranted.

NewsFlow-AI is intended to demonstrate responsible
AI orchestration, computational efficiency, and
practical information discovery while respecting
the rights and interests of content providers.

---

## Author

**M. Joseph Tomlinson IV, Ph.D., M.S.**

GitHub: https://github.com/mjtiv

---

## Project Philosophy

Traditional computational architectures and modern
AI capabilities can be combined to create practical,
cost-efficient, and extensible information-processing
systems.

Rather than delegating an entire computational workflow
to an autonomous AI agent, NewsFlow-AI demonstrates
how Python can orchestrate independent AI reasoning
tasks within a structured execution framework.

**Deterministic orchestration. Parallel execution.
Targeted AI reasoning. Practical results.**
