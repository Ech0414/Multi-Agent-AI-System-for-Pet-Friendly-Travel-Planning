# Pet-Friendly Travel Planning Multi-Agent System

## 1. Backend Development — Command-line Pet-Friendly Travel Planning Multi-Agent System

We developed a command-line pet-friendly travel planning multi-agent system to support pet owners traveling with dogs or cats in China. The chatbot integrates large language models, real-time data APIs, and a persistent knowledge base to generate pet-friendly, policy-compliant, and budget-aware travel plans.

### 1.1 Purpose

This pet travel planning agent addresses the gap between official pet travel policies and the practical realities encountered when traveling with pets. Although existing regulations state general requirements, they provide limited guidance on how these rules are applied in practice. Evidence from real travel cases suggests that many pet travel failures stem from unstated or inconsistently applied constraints rather than explicit policy violations.

To mitigate the above shortcomings, the system integrates multiple heterogeneous data sources into a unified knowledge base stored in Cosmos DB, incorporating both official policy documents and experiential pet travel records. From an engineering perspective, the core contribution of this project lies in the design and implementation of a modular multi-agent pipeline developed entirely in Python. In this architecture:

- `main.py` manages user onboarding and dialogue flow
- `agent1_orchestrator.py` coordinates intent classification, agent dispatch, and response assembly
- The retrieval layer consists of `agent2_rules.py`, `agent2_retrieval.py`, `agent2_gaode.py`, `agent2_serpapi.py`, and `agent2_weather.py`
- Planning and reasoning are handled by `agent3_fetcher.py`, `agent3_planning.py`, `agent3_reasoner.py`, and `agent3_finalizer.py`
- `helper.py` provides shared infrastructure for API access, database operations, and common utilities

### 1.2 Architecture

The command-line multi-agent system is structured into four conceptual layers:

1. **User Interface** — manages interaction through the command-line environment
2. **Orchestration** — responsible for decision making and routing tasks across agents
3. **Retrieval** — provides access to both external and internal data sources
4. **Planning and Reasoning** — performs constraint solving and itinerary generation

File-level architecture:

```
main.py
└── agent1_orchestrator.py
      ├── agent2_retrieval.py
      │     ├── agent2_rules.py
      │     ├── agent2_weather.py
      │     ├── agent2_gaode.py
      │     └── agent2_serpapi.py
      └── agent3_planning.py
            ├── agent3_fetcher.py
            ├── agent3_reasoner.py
            └── agent3_finalizer.py
helper.py
```

### 1.3 Run

```bash
python main.py
```

### 1.4 File Explanation

#### Entry Point

**`main.py`**

The file main.py serves as the entry point of the system and is responsible for managing the overall user experience. It does not contain business logic or planning algorithms. Instead, it functions as a controller that processes user input and delegates reasoning and retrieval tasks to downstream agents. Its responsibilities include prompting the user for a username and loading or creating a persistent profile from Cosmos DB, retrieving previously saved trip slots to support session continuation, and offering options to resume a previous trip, initiate a new trip, view conversation history, or activate emergency assistance. When emergency keywords are detected, such as "sick" or the input of "e" for emergency, main.py immediately invokes medical and hospital-search functions. In addition, when a new trip is created, it automatically triggers full itinerary generation while maintaining the main interaction loop and forwarding all user messages to agent1_orchestrator_streaming. By design, main.py ensures that modifications to the user interface do not affect the core behavior of the multi-agent pipeline.

#### Agent 1 — Orchestrator

**`agent1_orchestrator.py`**

Agent 1 acts as the central coordinator for all user interactions. Every message entering the system passes through this agent, which ensures consistency and proper routing. Its responsibilities include detecting the user's language and enforcing a consistent output language, loading and saving conversation history and user slots from Cosmos DB, and calling the analyze_message function to perform intent detection, mode classification, and slot extraction in a single large language model call. It also determines whether Agent 2 for retrieval or Agent 3 for planning should be invoked for a given request, assembles a structured context block that incorporates rules, weather, points of interest, pricing, constraints, and candidate plans, streams the final response back to the command-line interface in real time, and persists finalized trip plans for future recall. Agent 1 supports three modes of interaction, including pre-trip planning for future travel, trip companion support for real-time assistance during an ongoing trip, and general conversation that does not require planning.

#### Agent 2 — Retrieval

**`agent2_retrieval.py`**

The file agent2_retrieval.py forms the core of Agent 2 and is responsible for coordinating all external and internal data retrieval tasks. It executes its sub-agents in parallel through a thread pool to minimize latency and improve efficiency. The agent simultaneously manages rule retrieval, weather queries, point-of-interest searches, and online price searches, ensuring that diverse information sources are accessed in a timely manner. Streaming features are also implemented across Agent 2, allowing partial results such as weather data to be returned early, thereby enhancing the responsiveness of the multi-agent system. In addition, Agent 2 normalizes varied data sources into a unified structure, providing consistent input for downstream planning and reasoning in agent3.

**`agent2_rules.py`**

The file agent2_rules.py is a sub-agent of agent2_retrieval.py and is responsible for policy and rule interpretation within the system. It retrieves pet travel rules, agent policy documents, social media records of pet travel experiences, and breed-specific profiles for dogs and cats, all stored in Cosmos DB. A large language model is then applied to classify each rule into hard constraints, where violations directly invalidate a plan, and soft constraints, where violations incur penalties or warnings. The output is a structured evaluation expressed as pass, fail, or conditional across domains such as attractions, transport, health, and accommodation. This evaluation is subsequently consumed by Agent 3 to guide planning and reasoning.

**`agent2_weather.py`**

The file agent2_weather.py is a sub-agent of agent2_retrieval.py and is responsible for retrieving real-time and forecast weather information from the QWeather API. It provides current conditions, short-term and multi-day forecasts, minutely precipitation data, and lifestyle and comfort indices that support travel planning. The file is also designed to handle disruptions in external API calls, ensuring that itinerary planning and generation can continue even when weather data is temporarily unavailable.

**`agent2_gaode.py`**

The file agent2_gaode.py is a sub-agent of agent2_retrieval.py and is responsible for geospatial intelligence using the Gaode (Amap) API. Its functions include geocoding destination cities into latitude and longitude, performing keyword-based and proximity searches for hotels, restaurants, attractions, hospitals, and transport nodes, detecting pet-friendly indicators from point-of-interest metadata, normalizing ratings, price ranges, and contact information, and computing distances and routes between candidate locations. This file serves as the backbone of the system's spatial and location-aware reasoning, providing essential inputs for downstream planning and itineraries generation.

**`agent2_serpapi.py`**

The file agent2_serpapi.py is a sub-agent of agent2_retrieval.py and is responsible for retrieving live commercial and pricing data through the SerpAPI service. It collects information from Google Hotels, including prices and ratings, Google Maps listings for restaurants and attractions, and Google Flights schedules and fares. All results are combined into standardized response envelopes to ensure consistency and reliability in downstream processing, thereby supplying the planning and reasoning modules with uniform data inputs.

#### Agent 3 — Planning

**`agent3_planning.py`**

The file agent3_planning.py is the core module of Agent 3 and implements the system's main planning logic by transforming retrieved data and constraints into executable travel plans. Its functions include extracting structured constraints from user profiles, rules, and weather information, scoring candidate hotels, attractions, restaurants, and hospitals on a scale from 0 to 100, and generating day-by-day itineraries using distance-aware optimization. It also estimates total trip costs and validates them against user budgets, while grouping hotels into geographic zones to optimize accommodation choices. This file provides the foundation for coherent and practical travel plans that integrate user preferences with contextual data.

**`agent3_fetcher.py`**

The file agent3_fetcher.py is a sub-agent of agent3_planning.py and implements a fast, deterministic planning pass that operates without any large language model calls. Its purpose is to quickly generate a baseline travel plan, reduce perceived latency for the user, and provide intermediate results while LLM-based refinement runs in parallel. This design ensures that users receive immediate feedback and preliminary itineraries, which are later enhanced through more detailed reasoning and optimization.

**`agent3_reasoner.py`**

The file agent3_reasoner.py is a sub-agent of agent3_planning.py and performs LLM-enhanced refinement by re-processing constraints and scoring with deeper semantic understanding. It is particularly effective in handling ambiguous budget descriptions, interpreting implicit user preferences, and analyzing emergency situations. Through this refinement process, the module improves the accuracy and relevance of travel plans, ensuring that nuanced conditions and user needs are incorporated into the final output.

**`agent3_finalizer.py`**

The file agent3_finalizer.py is a sub-agent of agent3_planning.py and merges outputs from the Fetcher and Reasoner into a single coherent result. Refined results take precedence over fast results, and standard output fields such as budget summaries, compliance reports, and safety reminders are attached. The final output structure is validated before delivery, ensuring that Agent 1 can provide the user with a contract-compliant and reliable plan.

**`helper.py`**

The file helper.py provides the shared infrastructure layer that supports all agents in the system. It includes Azure OpenAI client wrappers, Cosmos DB initialization and query utilities, API wrappers for Gaode, QWeather, and SerpAPI, as well as intent analysis and agent routing helpers. Additional functions cover point-of-interest enrichment, such as pet-friendliness detection and rating normalization, along with conversation memory and trip plan persistence. By centralizing these functions, helper.py helps maintain consistency and reliable operation across the multi-agent pipeline, while also making the system easier to maintain and extend.

### 1.5 Data Flow (one user turn)

1. The user enters a message via `main.py`
2. Agent 1 analyzes intent and routing
3. Agent 2 retrieves rules, weather, POIs, and pricing in parallel
4. Agent 3 generates and refines itineraries
5. The response is streamed back to the user
6. The conversation and trip plan are persisted in Cosmos DB

---

## 2. Evaluation

### 2.1 Evaluation Framework

Automated evaluation for the pet travel agent using LLM-as-a-User and LLM-as-a-Judge: interaction quality (A/B), POI rating accuracy (MAE/RMSE), and intent classification (confusion matrix). The harness imports Pet-agentv11 and calls agent1_orchestrator (Tasks 1–2) and helper.classify_intent (Task 3) in process.

**Project layout**

```
pet-agent-eval/
├── main.py
├── requirements.txt
├── data/
│   ├── simulated_users.json      # 25 user profiles (5 groups × 5)
│   └── test_scenarios.json       # 20 scenarios (10 marked as core for Task 2)
├── results/                      # generated at runtime: JSON + figures/
│   └── simulated_queries.json    # Step 0: per-user travel queries (if generate ran)
├── src/
│   ├── models.py                 # LLM client wrappers (Azure, DeepSeek, Volc)
│   ├── petagent_paths.py         # PETAGENT_ROOT and default ../Pet-agentv11
│   ├── petagent_eval_context.py  # trip_context / user_profile aligned with v11 slots
│   ├── generate_data.py          # Step 0: profile→queries + intent test set
│   ├── task1_interaction.py      # Task 1: A/B + blind judges
│   ├── task2_poi_eval.py         # Task 2: POI MAE/RMSE
│   └── task3_intent.py           # Task 3: intent confusion matrix
└── eval/
    ├── judge_prompts.py
    ├── metrics.py
    └── visualize.py              # Plots from result JSON
```

### 2.2 How it ties to Pet-agentv11

| Piece | Role |
|---|---|
| `get_petagent_root()` in `src/petagent_paths.py` | Resolves the folder containing agent1_orchestrator.py and helper.py. Uses env `PETAGENT_ROOT` if set; else `../Pet-agentv11` relative to pet-agent-eval. |
| `build_trip_context_for_eval` / `build_user_profile_for_eval` | Fill city, date, days, lang, budget, pet_weight, etc., so the v11 orchestrator behaves like a normal pre-trip session. |
| Task 1 & 2 | `sys.path` insert + `from agent1_orchestrator import agent1_orchestrator` (non-streaming). |
| Task 3 | `from helper import classify_intent, detect_language` from the same root. |

Place a `.env` with the same keys v11 needs. dotenv is loaded in eval model code; v11 also expects env at runtime.

**`src/models.py` — model roles**

| Model | Provider | Used for |
|---|---|---|
| gpt-5-mini | Azure OpenAI | All eval steps (judge, baseline, fallbacks) |
| gpt-4.1-mini | Azure OpenAI | Baseline in Task 1, judge in Task 1 & 2 |
| deepseek / doubao / glm-4-7 | DeepSeek, Volc Ark | Step 0 data generation only |

**`data/simulated_users.json` — 25 profiles**

- SD01–SD05 — small dogs (Toy Poodle, Chihuahua, Pomeranian, Yorkie, Maltese)
- LD01–LD05 — large dogs (Golden Retriever, Labrador, Husky, German Shepherd, Samoyed)
- CT01–CT05 — cats (British Shorthair, Ragdoll, Scottish Fold, Siamese, Persian)
- EC01–EC05 — edge cases (senior, restricted breed, brachycephalic, post-op, etc.)
- FT01–FT05 — family / multi-pet

**Task 1 — Interaction quality (A/B)**

For each user, obtain a user message (from precomputed `results/simulated_queries.json` or gpt-5-mini role-play), run it through PetAgent and Baseline (gpt-4.1-mini) in parallel, then have both gpt-5-mini and gpt-4.1-mini act as blind judges scoring 1–10 on rationality, comprehensiveness, and personalization.

**Task 2 — POI rating accuracy (MAE/RMSE)**

Up to 10 core scenes × 10 representative users = up to 100 cells. Each cell requests 10 POIs. Metrics: per-POI predicted_rating vs. judge ground-truth (mean of two judge scores). POIs are produced via three layers: structured_parse → v11_reply_extraction → llm_simulation_fallback. Interpret MAE/RMSE cautiously when fallback_ratio is high.

**Task 3 — Intent classification (confusion matrix)**

Loads `data/test_queries.json` (typically 500 rows from Step 0). Maps v11 classify_intent output to 4 classes: pre_trip, trip_companion, emergency, conversation. Stratified sampling when `--task3-queries` is set.

### 2.3 Usage

```bash
cd pet-agent-eval
pip install -r requirements.txt

# Run Tasks 1–3 (defaults: 3 users, 6 cells, 40 intent queries)
python main.py --step all --seed 42
```

| Step | Command |
|---|---|
| Data generation (Step 0) | `python main.py --step generate` |
| Task 1 | `python main.py --step task1` |
| Task 2 | `python main.py --step task2` |
| Task 3 | `python main.py --step task3` |
| Plots | `python main.py --step visualize` |

Override defaults:

```bash
python main.py --step task1 --task1-users 6 --seed 42
python main.py --step task2 --task2-max-cells 12 --seed 42
python main.py --step task3 --task3-queries 80 --task3-workers 4 --seed 42
```

No subsampling (expensive):

```bash
python main.py --step task1 --task1-users 0
python main.py --step task2 --task2-max-cells 0
python main.py --step task3 --task3-queries 0
```

**Key CLI flags**

| Flag | Meaning |
|---|---|
| `--seed` | Subsampling RNG (default 42) |
| `--task1-users` | Users sampled from simulated_users (default 3; 0 = all 25) |
| `--task1-use-simulated-queries` | Load `results/simulated_queries.json` for user text |
| `--task2-max-cells` | Max (scene, user) cells to run (default 6; 0 = no cap) |
| `--task2-max-scenes` / `--task2-max-users` | Subsample grid dimensions first |
| `--task3-queries` | Stratified cap on intent rows (default 40; 0 = full file) |
| `--task3-workers` | ThreadPoolExecutor size for classify_intent (default 4) |

Override defaults via env: `EVAL_TASK1_USERS`, `EVAL_TASK2_MAX_CELLS`, `EVAL_TASK3_QUERIES`.

**Workload summary (code defaults)**

| Task | Default units | Rough v11 time (if ~5 min/call, serial) |
|---|---|---|
| Task 1 | 3 users | ~15 min + baseline + judges |
| Task 2 | 6 cells | ~30 min + 2× judges per cell |
| Task 3 | ≤40 intent lines | Usually a few to tens of minutes total |

### 2.4 Environment Variables

```env
# Azure OpenAI (eval + v11)
AZURE_OPENAI_ENDPOINT=https://your-endpoint.openai.azure.com/
AZURE_OPENAI_API_KEY=your_azure_key
AZURE_OPENAI_DEPLOYMENT_GPT5=gpt-5-mini
AZURE_OPENAI_DEPLOYMENT_GPT41=gpt-4.1-mini

# Azure AI Foundry / v11
FOUNDRY_PROJECT_ENDPOINT=https://your-foundry-endpoint
COSMOS_ENDPOINT=https://your-cosmos.documents.azure.com:443/
COSMOS_KEY=your_cosmos_key
COSMOS_DATABASE_ID=your_db_id
COSMOS_CONTAINER_ID=your_container_id

# Step 0 only — DeepSeek + Volc
DEEPSEEK_API_KEY=your_deepseek_key
VOLC_BASE_URL=https://ark.cn-beijing.volces.com/api/v3
VOLC_API_KEY=your_volc_key
VOLC_MODEL_DOUBAO=doubao-seed-2-0-lite-260215
VOLC_MODEL_GLM=glm-4-7-251222

# v11 — Gaode + QWeather
GAODE_API_KEY=your_gaode_key
QWEATHER_API_KEY=your_qweather_key
QWEATHER_API_HOST=devapi.qweather.com
```

**Notes**

- Never commit `.env`. Keys are read only from the environment.
- If v11 cannot be imported, Task 1 responses may contain `[PetAgent Error]`.
- When reporting results, state `--task1-users`, `--task2-max-cells`, `--task3-queries`, and `--seed`.

### 2.5 Conclusion

To conclude, the command-line multi-agent combined with real-world datasets and LLM reasoning, the system can address complex, constraint-heavy problems such as pet-friendly travel planning. By modeling travel risks and using experiential knowledge, the system gives more dependable and practical guidance than conventional travel assistants.

---

## 3. User Interface

**Purpose:** The User Interface is how people interact with our pet travel planning system. It is designed to be simple, clear, and connected to the backend. This section shows the project structure, main features, frontend setup, documents, and data flow, explaining how the system supports smooth trip planning.

### 3.1 UI Project Structure

```
UserInterface/
├── Pet-agent/          # Python Backend (Multi-Agent AI System)
├── front_end/          # React Frontend
├── group_info/         # Product Documentation (Chinese)
├── FRONTEND_PLAN.md    # Frontend Architecture Plan
├── schema_confirm.md   # API Schema Contract
└── front_back_plan.md  # Backend Integration Plan
```

### 3.2 Core Capabilities

| Feature | Description |
|---|---|
| Conversation Entry | Intent recognition, task routing, slot extraction |
| User Profile | User and pet profiles, recovery of historical trip data |
| Rules Engine | Pet-related policies for airlines, trains, and hotels |
| POI Retrieval | Search for hotels, restaurants, attractions, and hospitals |
| Weather Query | Real-time weather updates, forecasts, and rain alerts |
| Itinerary Planning | Multi-day travel plans with budget optimization |
| Emergency Services | Pet hospital search and emergency replanning |
| Map Routing | Route calculation and distance matrix |

### 3.3 Frontend — `front_end`

React-based user interface for the trip planning system.

```bash
cd front_end
npm install
npm run dev
```

### 3.4 Documentation

| Document | Content |
|---|---|
| `schema_confirm.md` | Defines the API data contract between the frontend and backend |
| `FRONTEND_PLAN.md` | Describes the frontend architecture and routing design |
| `front_back_plan.md` | Outlines the backend API structure and integration plan |

---

## Data

### 0. Database Configuration

**Azure Cosmos DB (Serverless)**

We use Azure Cosmos DB (Serverless) because it provides low-latency, auto-scaling document storage that fits our agent's need for fast rule retrieval and cost-efficient on-demand workloads.

### 1. Static Data

**`AGENTS.md`** defines strict operating rules for pet transport decisions and serves as a policy guardrail for consistent, auditable decisions when answering pet transport questions.

- Establishes the three rule files for pet transport decisions and elaborates the detailed information mentioned in each.
- Specifies mandatory decision principles (e.g., use the strictest rule, do not assume permission).

**Three Rule Files:**

- `pet_urban_transit_rules_beijing_shanghai_v1.json` — urban transit rules for Beijing and Shanghai (metro, light rail/tram, bus)
- `pet_air_transport_rules_cn_jinghu_compact_v1.json` — airline rules for the Beijing-Shanghai domestic corridor
- `pet_rail_transport_rules_cn_hsr_v1.json` — China high-speed rail rules (eligibility, size limits, documentation, and workflows)

### 1.1 Pet Profile Data

Purpose: Two cleaned JSON datasets prepared for Cosmos DB, providing breed-level physical and grooming attributes used by the agent to tailor recommendations by pet breed and weight.

**`Dog_AKC_data_cleaned_for_cosmos.json`**

A JSON array where each element is a dog breed profile sourced from the AKC website.

Fields: `breed_name`, `breed_url`, `height`, `weight`, `life_expectancy`, `shedding_level`, `coat_grooming_frequency`, `coat_type`, `coat_length`, `drooling_level`, `id`, `type` (dog_profile), `subtype` (akc_dog_profile), `source_file`

**`Cat_PURINA_data_cleaned_for_cosmos.json`**

A JSON array where each element is a cat breed profile sourced from the Purina website.

Fields: `url`, `breed_name`, `size`, `weight`, `coat`, `color`, `lifespan`, `id`, `type` (cat_profile), `subtype` (purina_cat_profile), `source_file`

### 1.2 Pet Transport Rules

Purpose: Three JSON rule datasets used for pet transport eligibility checks. All transport rules focus on Beijing and Shanghai, sourced from official websites to ensure rigor. These datasets set the baseline for agent route-planning decisions, helping pet owners notice requirements in advance and complete their trips smoothly.

**`pet_rail_transport_rules_cn_hsr_v1.json`**

Describes pet transport restrictions, container requirements, and process flows for high-speed rail.

Sections: `sources`, `service_overview`, `eligibility_rules`, `container_requirements`, `booking_and_station_flow`, `restrictions_summary`, `agent_facing_decision_fields`

**`pet_air_transport_rules_cn_jinghu_compact_rules_engine_v1.json`**

Compact rules engine for domestic air travel on the Beijing–Shanghai corridor. Produces automatic pass/fail decisions based on hard-stop rules.

Sections: `meta`, `required_inputs`, `evaluation_contract`, `airlines`

> Note: `hard_stop` rules must pass; soft failures return warnings. Conflicting rules use the strictest threshold.

**`pet_urban_transit_rules_beijing_shanghai_rules_engine_v1.json`**

Rules-engine-ready city and mode rules for metro, light rail/tram, and bus. Default decision is denied unless an explicit working-service-animal exception applies.

Sections: `decision_policy`, `required_inputs`, `common_entities`, `cities`, `agent_notes`

### 1.4 Pet Hospital Data

Purpose: A lightweight, offline reference of pet hospitals and clinics in Beijing and Shanghai for emergency handling and service planning. Enables the agent to quickly locate medical support, compare service focus (cat/dog), and retrieve contact and opening hours. Also serves as a reliable fallback when map or POI APIs are unavailable.

**`Hospital_Clinic.json`**

A JSON array of pet hospitals and clinics in Beijing and Shanghai. Keep UTF-8 encoding.

Fields: `city`, `categories` (cat, dog, cat and dog), `name`, `detail`, `address`, `contact`, `opening_time`

### 1.5 Pet Hotel Data

Purpose: Supports accommodation recommendation and itinerary planning by providing a pre-filtered pool of pet-friendly hotels in Beijing and Shanghai. Enables fast shortlisting, basic contact lookup, and cross-referencing with nearby POIs and transport routes, especially when real-time hotel APIs are unavailable.

**`all_pet_friendly_hotels_merged.json`**

A curated list of pet-friendly hotels in Beijing and Shanghai across a wide range of price levels, built using Booking.com's pet-friendly filters. The top level is a JSON array where each element is a hotel object. Keep UTF-8 encoding.

Fields: `id`, `type` (hotel), `city`, `name`, `address`, `contact`

---

### 2. Static Data — Social Media Data

**`AGENTS_Knowledge_FromSocialMedia.json`**

Purpose: A specialized pet travel dataset crawled from social media platforms such as Zhihu and Xiaohongshu using keywords like "pet travel", focusing on implicit constraints and long-tail travel pitfalls absent from official documents. Official policies provide only basic, generalized provisions with limited practical details. Real-world cases reveal that many pet travel failures stem from unstated or inconsistently applied constraints — for example, some airlines only recognize vaccination certificates from designated hospitals despite vague official requirements. Supported by this dataset, the agent can cope with diverse edge cases, provide tailored suggestions according to pet breeds and weights, and sustain a timely, accurate knowledge base with regular updates.

Posts and comments are processed through EDA → rule-based cleaning → LLM structured extraction → (optional) Azure Cosmos DB load, producing a rule-oriented knowledge base for downstream agents.

### 3.1 Repository Layout

| Path | Description |
|---|---|
| `raw_data/` | Source JSON exports (one subdirectory per platform) |
| `scripts/eda_unified.py` | Step 1: Align fields across platforms, stats, unified CSVs |
| `step2_data_cleaning.py` | Step 2: Business-rule filter + dual track (post SOP / comment edge cases) |
| `step3_llm_extraction.py` | Step 3: Context-aware LLM extraction to JSON |
| `import_to_cosmos.py` | Step 4 (optional): Bulk load into Azure Cosmos DB |
| `outputs/` | Artifacts from each stage (CSV / JSON) |
| `.env` | Local secrets (do not commit) |

**Prerequisites**

```bash
pip install pandas openai tqdm python-dotenv azure-cosmos
```

Python 3.10+ recommended.

---

## 3. Dynamic Data: API Integration

This module provides a real-time data layer for the Pet Travel Agent. Each tool has an explicit input/output schema, a consistent response envelope, and predictable error semantics, improving reproducibility, reliability (via timeouts and fallback), and interpretability.

### 2.1 Amap / Gaode Map

Purpose: Provide geospatial capabilities — geocoding, POI retrieval, distance estimation, routing, and live traffic — foundational for itinerary planning and nearby-services discovery (e.g., find pet hospitals near a hotel, compute travel time between attractions).

Key tools (schemas in `schemas/`):

- `tool.gaode.geocode` — address → normalized locations (lng, lat) + administrative fields
- `tool.gaode.poi_around` — center location → nearby POIs (keywords, types, radius, paging)
- `tool.gaode.poi_keyword` — keyword search (city-limited or location-biased)
- `tool.gaode.poi_detail` — POI id → detailed POI record
- `tool.gaode.distance` — origins/destinations → simplified distance/time results
- `tool.gaode.route_walking` / `route_driving` / `route_transit` / `route_bicycling` — point-to-point routing
- `tool.gaode.route_matrix` — batch routing over many origin–destination pairs
- `tool.gaode.traffic_live` — live traffic status around a center point

### 2.2 QWeather

Purpose: Provide environmental context — current conditions, minute-level precipitation, multi-day forecasts, and life indices — to adjust plans and reduce weather-related risks for pets (heat stress, heavy rain, poor outdoor comfort).

Key tools (schemas in `schemas/`):

- `tool.qweather.now` — real-time conditions (temperature, feels-like, humidity, wind)
- `tool.qweather.minutely` — precipitation trend over ~2 hours
- `tool.qweather.forecast` — daily forecast (3-day / 7-day) for multi-day trip planning
- `tool.qweather.indices` — life indices (UV/comfort/sport/etc.) for user-facing cautions

### 2.3 SerpApi (primarily Google Flights)

Purpose: Provide transportation options via Google Flights (prices, schedules, airlines, durations, and carbon emissions) to support end-to-end travel planning when flights are part of the itinerary.

Key tools (schemas in `schemas/`):

- `tool.serpapi.google_flights` — IATA airport codes + dates → best_flights options and tokens
- `tool.serpapi.google_maps_attractions` / `google_maps_restaurants` — POI discovery via Google Maps
- `tool.google.hotels.search` / `detail` / `error` — dynamic lodging availability and price exploration
