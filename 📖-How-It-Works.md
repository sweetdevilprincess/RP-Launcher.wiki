## 📖 How It Works

Kinda nerdy behind the scenes stuff if you want to know

### Three-Process Architecture

```
Launcher (launch_rp_tui.py)
  ├─ Manages processes
  ├─ Handles Python environment
  └─ Starts bridge and TUI
      │
      ├─ Bridge (tui_bridge.py) ─────┐
      │   ├─ Calls Claude API        │
      │   ├─ Runs automation agents  │  IPC via
      │   ├─ Manages state files     │  JSON files
      │   └─ Background processing   │
      │                              │
      └─ TUI (rp_client_tui.py) ─────┘
          ├─ Terminal interface
          ├─ Chat display
          ├─ Text input
          ├─ F-key overlays
          └─ Context panel
```

### Processing Pipeline

```
Your Message
    ↓
🔍 Immediate Agents (3-5s)
    ├─ Quick Entity Analysis (Tier 1/2/3 classification)
    ├─ Fact Extraction (5 key facts per entity)
    ├─ Memory Extraction (2-5 relevant memories)
    └─ Plot Thread Extraction (2-5 relevant threads)
    ↓
💬 Claude Response (10-30s)
    ├─ Cached context (TIER_1 files)
    ├─ Dynamic prompt (agent results + your message)
    └─ Extended thinking modes (6 levels)
    ↓
🔄 Background Agents (15-30s, hidden)
    ├─ Response Analyzer (scene type, pacing, tension)
    ├─ Memory Creation (extract memorable moments)
    ├─ Relationship Analysis (track changes)
    ├─ Plot Thread Detection (new/resolved threads)
    ├─ Knowledge Extraction (world facts)
    └─ Contradiction Detection (fact-checking)
    ↓
💾 State Updates
    └─ All files updated via debounced write queue
```

**Timeline:**
- **T+0**: Send message
- **T+3-5s**: Immediate agents complete
- **T+10-30s**: Claude response arrives (you start reading)
- **T+10-45s**: Background agents work (while you type next message)
- **Total perceived latency**: Just the Claude response time
---

## 🔧 Development

### Built With
- **Python 3.10+** - Core system
- **Textual** - Terminal UI framework
- **Anthropic SDK** - Claude API integration
- **OpenRouter** - DeepSeek API (for agent analysis)
- **Node.js** - SDK bridge (optional)

### Architecture Highlights
- **Pipeline pattern** for stage-based execution
- **Event bus** for decoupled monitoring
- **Write queue** with per-file debouncing
- **Agent factory** for extensible agents
- **Configuration container** for type-safe config
- **Context object** for immutable data flow

### Adding a Custom Agent

See [AGENT_DEVELOPMENT_GUIDE.md](docs/Working%20Guides/AGENT_DEVELOPMENT_GUIDE.md) for complete instructions.

**Quick version:**
1. Create file in `src/automation/agents/background/` or `immediate/`
2. Extend `BaseAgent` class
3. Implement 5 required methods:
   - `get_agent_id()`
   - `get_description()`
   - `gather_data()`
   - `build_prompt()`
   - `format_output()`
4. Register in `AgentFactory.registry`
5. Add to `automation_config.json`
6. Update documentation
