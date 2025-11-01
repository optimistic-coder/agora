# 🏛️ Agora - AI Debate System with Memory

A sophisticated debate platform where AI agents maintain consistent positions and remember their arguments throughout discussions.

## 🚀 Quick Start

### Backend (WebSocket Server)
```bash
cd backend
go run websocket_server.go main_websocket.go
```

### Frontend (React App)
```bash
cd frontend
npm run dev
```

## 🧠 Memory System Features

### Core Memory Components

1. **Agent Memory** - Each agent maintains:
   - Core philosophical position (unchangeable stance)
   - Complete conversation history
   - Key arguments made
   - Personality traits
   - Opponent's statements

2. **Consistency Enforcement**
   - Contradiction detection
   - Position reinforcement
   - Contextual prompting

3. **Persistent Storage**
   - Auto-save functionality
   - Memory exports/imports
   - Backup system
   - Statistics tracking

## 🚀 Getting Started

### Prerequisites
- Go 1.21+
- NATS server running locally (default port)
- Hugging Face API token

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   cd backend
   go mod tidy
   ```

3. Start NATS server:
   ```bash
   # Install NATS if not already installed
   # Then run:
   nats-server
   ```

4. Run the system:
   ```bash
   go run main.go
   ```

## 🎭 Available Agents

The system creates three philosopher agents with distinct positions:

1. **Theist Philosopher**
   - Position: Believes in God's existence
   - Traits: faithful, logical, respectful, traditional

2. **Atheist Philosopher**
   - Position: Believes there's insufficient evidence for God
   - Traits: scientific, skeptical, evidence-based, rational

3. **Agnostic Philosopher**
   - Position: Believes God's existence is unknowable
   - Traits: cautious, open-minded, philosophical, empirical

## 💡 Usage Commands

- `stats` - View memory statistics for all agents
- `export [agent_id]` - Export specific agent's memory
- `quit` - Exit the system
- Any other text - Start a debate on that topic

## 🔧 Memory Architecture

### Message Structure
```go
type Message struct {
    ID        string    // Unique identifier
    AgentID   string    // Who said it
    Content   string    // The actual message
    Timestamp time.Time // When it was said
    Topic     string    // Debate topic
    Position  string    // Agent's stance
}
```

### Memory Management
- **Short-term**: Last 3-5 messages for immediate context
- **Long-term**: Complete conversation history
- **Persistent**: Automatic disk storage
- **Contradictions**: Detection and prevention system

## 🎯 Key Features

### 1. Position Consistency
Agents maintain their core philosophical positions throughout debates, preventing flip-flopping or contradictory statements.

### 2. Contextual Awareness
Each response considers:
- Previous statements made
- Opponent's arguments
- Core position reinforcement
- Personality trait consistency

### 3. Memory Persistence
- Automatic saves every few minutes
- Manual export/import capabilities
- Backup system with cleanup
- Statistics and analytics

### 4. Contradiction Detection
Simple keyword-based system to prevent agents from contradicting their previous statements.

## 📊 Memory Statistics

The system tracks:
- Total messages per agent
- Key arguments made
- Debate participation
- Memory usage
- Timestamp tracking

## 🔄 Extending the System

### Adding New Agents
```go
agentID := "new_philosopher"
corePosition := "Your philosophical position here"
traits := []string{"trait1", "trait2", "trait3"}

memoryManager.InitializeAgent(agentID, corePosition, traits)
PhilosopherAgentWithMemory(nc, memoryManager, agentID)
```

### Custom Memory Behaviors
Modify the `GenerateContextualPrompt` method in `memory.go` to customize how agents use their memory.

### Enhanced Contradiction Detection
Implement more sophisticated NLP techniques in the `DetectContradiction` method.

## 🛠️ Technical Details

### Technologies Used
- **Go**: Backend language
- **NATS**: Message broker for agent communication
- **Hugging Face API**: LLM inference
- **JSON**: Memory serialization

### Architecture
```
Main App
├── Memory Manager
├── Multiple Agents
│   ├── Theist Agent
│   ├── Atheist Agent
│   └── Agnostic Agent
├── NATS Communication
└── Persistent Storage
```

## 🔮 Future Enhancements

1. **Advanced NLP**: Semantic similarity for better contradiction detection
2. **Web Interface**: React frontend for visual debates
3. **More Agent Types**: Different philosophical schools
4. **Debate Moderation**: AI moderator to guide discussions
5. **Emotion Tracking**: Agents with emotional states
6. **Learning System**: Agents that evolve their arguments

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Submit a pull request

## 📄 License

MIT License - Feel free to use and modify for your projects!

---

*"In the marketplace of ideas, memory is the merchant's ledger."* 🏛️