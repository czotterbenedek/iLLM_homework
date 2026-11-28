# Technical Documentation: Multi-Agent BPMN Process Assistant

This document describes the architecture, agent orchestration, and key technical solutions of the **Multi-Agent BPMN Process Assistant**—a local-first conversational system that turns natural-language process descriptions into validated, interactive BPMN 2.0 diagrams using the **GitHub Copilot SDK** and a locally running **Ollama** LLM (`qwen2.5:7b` by default).

---

## 1. System Architecture & Logical Structure

A core design decision in this project is **separating LLM reasoning from XML and diagram generation**. Small local models (3B–7B parameters, constrained to an 8 GB RAM laptop) are unreliable at producing verbose BPMN 2.0 XML and Diagram Interchange (DI) coordinates directly. Instead, agents exchange a compact, layout-free JSON representation (the **Process Spec**), while deterministic backend modules handle normalization, validation, layout, and XML serialization.

```mermaid
flowchart TD
    subgraph UI["Presentation Layer"]
        APP["Streamlit Chat Interface (Session State, Async Polling)"]
        VIEWER["Interactive BPMN Viewer (Zoom, Pan, SVG/BPMN Export)"]
    end

    subgraph ORCH["Multi-Agent Orchestration"]
        SUP["Session Orchestrator & Correction Loop"]
        LOADER["Prompt & Agent Configuration Loader"]
        CFG["Declarative YAML Agent Definitions & Shared Snippets"]
    end

    subgraph TOOLS["Copilot SDK Tools"]
        T_BUILD["Tool: build_process_model"]
        T_VAL["Tool: validate_process_model"]
    end

    subgraph ENGINE["Deterministic BPMN Engine"]
        SCHEMAS["Data Schemas (Process Spec, Node, Flow, Lane)"]
        SPEC["Spec Parser, Normalizer & Connectivity Repair"]
        VAL["Semantic & Structural BPMN Validator"]
        LAYOUT["Automatic Left-to-Right & Swimlane Layout"]
        GEN["BPMN 2.0 XML + DI Generator"]
        PARSE["BPMN XML-to-Spec Parser"]
    end

    APP -->|"User instruction + current spec"| SUP
    SUP --> LOADER
    LOADER --> CFG
    SUP <-->|"Copilot SDK Session + Tool Calls"| T_BUILD
    SUP <-->|"Copilot SDK Session + Tool Calls"| T_VAL
    T_BUILD --> SPEC
    T_BUILD --> VAL
    T_VAL --> VAL
    SUP -->|"Final Spec -> XML"| GEN
    GEN --> LAYOUT
    SUP -->|"Validation Result + XML"| APP
    APP --> VIEWER
    SPEC --> SCHEMAS
    VAL --> SCHEMAS
```

### Logical Component Overview

| Component | Responsibility |
| --- | --- |
| **Session Orchestrator** | Manages the Copilot SDK client, local Ollama provider configuration, session lifecycle, bounded self-correction loop, and fallback spec extraction. |
| **Declarative Agent Configs** | YAML-based agent roles, system prompts, and turn templates with shared guideline snippets injected via placeholders. |
| **Modeling & Validation Tools** | Copilot SDK tool wrappers (`build_process_model` and `validate_process_model`) with tolerant argument parsing designed for small local LLMs. |
| **Data Schemas** | Structured definitions for the layout-free Process Spec (`lanes`, `nodes`, `flows`), validation reports, and assistant responses, plus the JSON schema exposed to the LLM. |
| **Spec Normalizer & Repair** | Maps informal type aliases to canonical BPMN types, sanitizes identifiers, repairs minor connectivity gaps, and summarizes model changes. |
| **BPMN Validator** | Performs semantic checks on the Process Spec (connectivity, start/end events, gateways, lanes) and structural checks on the generated XML and DI elements. |
| **Layout & XML Generator** | Computes a deterministic left-to-right grid layout with swimlane sizing and loop routing, then serializes standard OMG BPMN 2.0 XML. |
| **Presentation Layer** | Streamlit web interface with background task execution and an embedded interactive BPMN viewer supporting zoom, pan, and SVG/BPMN export. |

---

## 2. Multi-Agent Structure & Configuration

The system defines three specialized agents loaded from YAML configuration files and registered on the Copilot SDK session:

```mermaid
flowchart LR
    USER["User Prompt"] --> SUP["Supervisor"]
    SUP -->|"1. Classify: NEW / CHANGE / QUESTION / UNCLEAR"| SUP
    SUP -->|"2. Delegate modeling"| BUILDER["BPMN Builder"]
    SUP -->|"3. Delegate review"| VALIDATOR["BPMN Validator"]
    BUILDER -->|"Calls"| TB["Tool: build_process_model"]
    VALIDATOR -->|"Calls"| TV["Tool: validate_process_model"]
    SUP -.->|"Fallback if delegation fails"| TB
    SUP -.->|"Fallback if delegation fails"| TV
```

### Why This Design?
- **Separation of Concerns:** The **BPMN Builder** focuses exclusively on translating business requirements into a valid Process Spec JSON, while the **BPMN Validator** acts as an adversarial reviewer checking both tool-reported errors and semantic alignment with the user's request (such as missing steps, vague task names, or unlabeled gateway branches).
- **Prompt Modularity:** The Process Spec format and BPMN modeling guidelines are maintained in a single shared configuration snippet and injected into each agent's prompt using placeholders. This guarantees consistency without duplicating rules across agent definitions.
- **Strict Tool Sandboxing:** Because the Copilot SDK includes built-in agentic tools (such as shell execution and file read/write), a permission handler rejects all non-modeling requests, ensuring the local LLM cannot perform actions outside process modeling.

---

## 3. The Agent Loop & Self-Correction Pipeline

A key challenge with 7B local models is that they occasionally omit specification tags, produce disconnected nodes, or forget required start and end events. The orchestrator wraps the multi-agent interaction in a **bounded self-correction loop** (configured via `BPMN_MAX_CORRECTIONS`, set to `1` or `2` rounds) followed by deterministic auto-repair.

```mermaid
sequenceDiagram
    participant UI as "Streamlit Interface"
    participant Orch as "Session Orchestrator"
    participant SDK as "Copilot Session (Ollama)"
    participant Tools as "Modeling & Validation Tools"
    participant Engine as "Deterministic BPMN Engine"

    UI->>Orch: Send user instruction + current spec
    Orch->>Orch: Render new-model or modify-model prompt template

    loop Attempt 0 .. Max Corrections
        Orch->>SDK: Send prompt and wait (with extended timeout)
        SDK->>Tools: build_process_model(spec)
        Tools-->>SDK: status, errors, warnings, normalized spec
        SDK->>Tools: validate_process_model()
        Tools-->>SDK: valid, errors, warnings
        SDK-->>Orch: Assistant reply + process spec
        Orch->>Orch: Extract spec, normalize & validate
        alt Model is valid
            Note over Orch: Exit correction loop early
        else Missing spec or validation errors
            Orch->>Orch: Render correction prompt with error details
        end
    end

    alt Still invalid after correction loop
        Orch->>Engine: Run automatic connectivity repair
    end
    Orch->>Engine: Generate BPMN 2.0 XML + validate XML/DI
    Orch-->>UI: Return clean message, XML, validation report & changes
```

### Why This Loop Works Well for Local LLMs
1. **Dual Spec Recovery:** Local models sometimes place the updated JSON inside the tool call (`build_process_model`) and forget to repeat it in the final reply text, or vice versa. The orchestrator inspects the reply text first (supporting tagged blocks, Markdown code fences, bare JSON, and XML) and falls back to the latest model recorded by the build tool.
2. **Clean Conversational Output:** All JSON blocks, specification tags, and XML fragments are stripped before returning the reply to the chat UI, so business users only see plain-language explanations.
3. **Conversational Short-Circuit:** Questions ending with a question mark that contain no modeling action verbs return immediately when no model change is indicated, avoiding unnecessary correction retries.

---

## 4. Key Subtasks & Implementation Details

### 4.1 Connecting Copilot SDK to Local Ollama (8 GB RAM Optimization)
The orchestrator configures the Copilot SDK to communicate with a locally running Ollama instance through its OpenAI-compatible completions endpoint. Below is the exact provider and session configuration used to establish the connection:

```python
provider = {
    "type": "openai",
    "wire_api": "completions",
    "model_provider": "ollama",
    "base_url": f"{self.base_url}/v1",
    "api_key": os.getenv("OLLAMA_API_KEY", "ollama"),
    "model_id": self.model,
    "wire_model": self.model,
}
return await self._client.create_session(
    model=self.model,
    provider=provider,
    custom_agents=[custom_agent(name) for name in AGENT_CONFIGS],
    agent=supervisor["name"],
    tools=[create_build_tool(self._record_build), create_validate_tool(self._latest_spec)],
    system_message={"mode": "append", "content": supervisor.get("system_message", "")},
    on_permission_request=_reject_builtin_tools,
    enable_session_store=False,
    memory={"enabled": False},
    custom_agents_local_only=True,
)
```

#### Detailed Breakdown of the Provider & Session Configuration

**Provider Dictionary:**
- **`type` (`"openai"`):** Instructs the Copilot SDK to use its OpenAI-compatible client adapter rather than a proprietary cloud backend.
- **`wire_api` (`"completions"`):** Selects the standard OpenAI Chat Completions wire format, which Ollama's local server implements reliably for both text generation and tool calling.
- **`model_provider` (`"ollama"`):** Identifies Ollama as the underlying runtime provider for telemetry and routing inside the SDK.
- **`base_url` (`f"{self.base_url}/v1"`):** Points requests to the local Ollama server's OpenAI-compatible `/v1` endpoint (defaulting to `http://localhost:11434/v1`), keeping all inference traffic on localhost.
- **`api_key`:** Supplies a placeholder key (`"ollama"` by default via environment configuration), satisfying the OpenAI client requirement without needing external credentials.
- **`model_id` & `wire_model` (`self.model`):** Explicitly binds both the logical model identifier and the wire-level model name sent to Ollama (such as `qwen2.5:7b`), ensuring Ollama loads and runs the intended quantized model.

**Session Creation Parameters:**
- **`model` & `provider`:** Pairs the selected local model name with the custom Ollama provider configuration above.
- **`custom_agents` & `agent`:** Registers the three YAML-defined agents (`Supervisor`, `BPMN_builder`, and `BPMN_validator`) and sets the Supervisor as the primary entry-point agent handling user turns.
- **`tools`:** Exposes only the two domain-specific tools (`build_process_model` and `validate_process_model`), keeping the tool surface minimal so a 7B model can select tools accurately.
- **`system_message` (`mode: "append"`):** Appends the Supervisor's global system rules (such as staying on-topic, replying in the user's language, and never outputting raw XML) to the session's base instructions.
- **`on_permission_request`:** Attaches a strict permission callback that automatically rejects any built-in Copilot tools (file access, shell commands, web browsing), enforcing a secure, modeling-only sandbox.
- **`enable_session_store` (`False`) & `memory` (`{"enabled": False}`):** Disables disk-based session persistence and long-term cross-session memory. On an 8 GB RAM laptop, this prevents context bloat and reduces KV-cache memory pressure; starting a new process cleanly replaces the session.
- **`custom_agents_local_only` (`True`):** Restricts agent resolution strictly to the locally registered custom agents, preventing the SDK from attempting to fetch or invoke remote agent definitions.

### 4.2 Tolerant Tool Input & Spec Normalization
Small local models frequently pass stringified JSON instead of objects, omit the outer specification wrapper, or invent informal node types (such as `"xor"`, `"timer"`, or `"human"`). The modeling tools tolerate these variations during argument parsing, and the normalization pipeline maps informal aliases to canonical BPMN 2.0 types, sanitizes element IDs, and ensures valid swimlane references. If connectivity errors still remain after the LLM correction loop, an automatic connectivity-repair step inserts missing start or end events and bridges dead-end nodes so the diagram remains renderable.

### 4.3 Semantic & Structural Validation
Validation runs in two stages: first, semantic validation checks graph topology (unique IDs, start events with no incoming flows, end events with no outgoing flows, reachability from start events, dead-end detection, and lane assignment) and emits warnings for modeling best practices (such as unlabeled decision branches or tasks with multiple outgoing flows). Second, structural validation verifies the serialized XML namespaces and Diagram Interchange (DI) shape and edge coverage before rendering.

### 4.4 Deterministic Layout & BPMN 2.0 XML Generation
The layout engine assigns nodes to left-to-right columns via topological traversal, stacks parallel or alternative branches into rows, groups elements into horizontal swimlanes inside a pool when lanes are defined, and routes backward loop edges cleanly below the main flow. The XML generator then combines the normalized Process Spec with the computed coordinates to emit standards-compliant OMG BPMN 2.0 XML ready for rendering.

---

## 5. User Interface & Execution Model (Outline)

The Streamlit frontend provides a two-column workspace with the conversation on the left and the live diagram and validation status badge on the right. Because local 7B inference can take tens of seconds per turn, model requests are dispatched asynchronously to a background worker pool with an extended timeout (`COPILOT_TIMEOUT=300`), while a lightweight polling fragment updates the elapsed timer every second without blocking the UI. The diagram panel embeds `bpmn-js` in a custom component supporting zoom, pan, fit-to-screen, and client-side **SVG** and **BPMN** file downloads, re-importing the diagram only when the XML changes so the user's viewport state is preserved across chat turns.
