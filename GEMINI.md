# Magic: The Gathering Deck Collection - Gemini Integration Guide

This guide outlines how to use this Magic: The Gathering deck brewing and testing repository with the Gemini CLI, leveraging external services for enhanced functionality.

## 🎯 Overview

This repository provides a complete workflow for:
- **Researching** MTG cards using Scryfall integration
- **Building** competitive deck lists in MTG Arena format
- **Testing** deck strategies with simulated gameplay
- **Organizing** decks by format and development stage
- **Analyzing** meta positioning and matchups

## 🛠️ Prerequisites

- Basic familiarity with Magic: The Gathering
- MTG Arena account (for importing final deck lists)

## ⚙️ External Server Integration

This repository is designed to work with external services for full functionality. While Gemini does not directly configure these, you would typically set them up as follows:

### 1. MTG Server (e.g., `mtg-mcp-server`)
**Purpose**: Deck simulation and testing

**Key Functions**:
- `upload_deck`: Import deck lists for testing
- `draw_card`: Simulate card draws
- `play_card`: Test gameplay scenarios
- `view_hand`: Check current hand state
- `mulligan`: Test opening hands
- `view_deck_stats`: Analyze deck composition

### 2. Scryfall Server (e.g., `scryfall-mcp-server`)
**Purpose**: Card research and discovery

**Key Functions**:
- `search_cards`: Find cards by complex queries
- `get_card_by_name`: Get specific card details
- `get_random_card`: Discover new cards for inspiration

*(Note: The original project mentions `npm install -g https://github.com/artillect/mtg-mcp-servers.git` for these servers. You would need to ensure these services are running and accessible to your environment for the agent to interact with them.)*

## 📁 Repository Structure

```
magic_decks/
├── README.md              # Project overview
├── GEMINI.md              # This file (Gemini-specific instructions)
├── .gitignore             # Excludes personal deck files
├── standard/              # Standard format decks
├── historic/              # Historic format decks
├── explorer/              # Explorer format decks
├── timeless/              # Timeless format decks
├── brawl/                 # Brawl format decks
├── draft_ideas/           # Draft archetypes and strategies
├── brewing/               # Work-in-progress deck ideas
└── completed/             # Finalized, tested deck lists
```

## 🚀 Getting Started

### 1. Clone and Setup
```bash
git clone <your-repo-url> magic_decks
cd magic_decks
```

### 2. Begin Deck Development with Gemini
Once your external services are running and accessible, you can ask Gemini to help with tasks such as:

- "Help me build a competitive Standard deck for the current meta"
- "Research cards for a Boros aggro strategy"
- "Test this deck list and analyze its performance"

## 📋 Deck Development Workflow

### 1. Research Phase
- Use card research tools (e.g., via the Scryfall server) to find relevant cards.
- Example queries:
  - "Search for Standard-legal cards with equipment synergies"
  - "What's the current meta like for Standard BO1?"
  - "Find cards similar to Lightning Bolt in current Standard"

### 2. Initial Build
- Create draft deck lists in the `brewing/` directory.
- Use descriptive naming, e.g., `boros_equipment_aggro_v1.txt`.
- Follow the MTG Arena import format (see Format Guide below).

### 3. Testing Phase
- Upload your deck to the MTG server for simulation and testing.
- Example commands:
  - "Upload this deck to the MTG server for testing"
  - "Simulate some opening hands"
  - "Test how this deck performs against aggro"

### 4. Refinement
- Iterate based on testing results.
- Adjust mana curve and synergies.
- Consider meta positioning.

### 5. Finalization
- Move completed decks to the appropriate format folder (e.g., `standard/`, `historic/`).
- Document strategy and sideboard plans.
- Test in MTG Arena.

## 📝 MTG Arena Format Guide

### ⚠️ Critical: Arena Import Compatibility
**MTG Arena CANNOT import deck lists with inline comments or section headers.**

### ✅ Correct Format
```
Deck
4 Lightning Bolt
4 Monastery Swiftspear
2 Embercleave
1 Castle Embereth

Sideboard
2 Roiling Vortex
3 Redcap Melee
```

### ❌ Wrong Format (Will Fail)
```
Deck
// Creatures
4 Monastery Swiftspear
// Spells  
4 Lightning Bolt
```

### Format Rules
- **NO** inline comments (`//` or `#`)
- **NO** section dividers within deck list
- **Only** card quantities and names
- **Comments allowed** only at top (before "Deck") or bottom (after deck)
- **Blank line** separates main deck from sideboard

## 🏆 Best Practices

### Deck Building
- **Start with a clear strategy** (aggro, midrange, control, combo)
- **Know the meta** - research current tier lists
- **Test extensively** before finalizing
- **Consider mana curve** and consistency
- **Plan sideboard** for major matchups

### File Organization
- Use **descriptive filenames** with format prefix
- **Version your iterations** (`_v1`, `_v2`, etc.)
- **Date stamp** important versions
- **Move tested decks** to appropriate format folders

### Gemini Integration
- **Be specific** in your requests to the agent.
- **Ask for testing** after major changes.
- **Request meta analysis** for competitive decks.
- **Use iterative refinement** based on feedback.

## 🐛 Troubleshooting

### MTG Arena Import Fails
- **Check for inline comments** - remove all `//` and `#` within deck list
- **Verify card names** are exact (including spaces)
- **Ensure proper format** with "Deck" header
- **Use blank line** to separate sideboard

### External Server Issues
- **Verify installation** and accessibility of required servers.
- **Review server logs** for error messages.

### Card Legality Problems
- **Use Scryfall queries** with `f:standard` for format verification.
- **Check ban lists** regularly.
- **Verify set rotation** dates.
- **Double-check new releases**.

## 📚 Resources

- [MTG Arena](https://magic.wizards.com/en/mtgarena) - Official client
- [Scryfall](https://scryfall.com/) - Card database and search
- [MTGGoldfish](https://www.mtggoldfish.com/) - Meta analysis and decklists
- [EDHREC](https://edhrec.com/) - Commander deck building

## 🤝 Contributing

This is a personal deck collection, but the project structure and workflow can be adapted for:
- **Team brewing sessions**
- **Tournament preparation**
- **Format analysis projects**
- **Card evaluation frameworks**

## 📄 License

Personal use project. Deck lists and strategies are provided as-is for educational and competitive purposes.

---

**Happy brewing!** 🎴✨

*Use Gemini to turn your deck ideas into tournament-winning realities.*