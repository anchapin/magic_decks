# Magic: The Gathering Deck Collection

A comprehensive Magic: The Gathering deck brewing and testing repository designed for use with Claude Code and Model Context Protocol (MCP) servers.

## 🎯 Overview

This repository provides a complete workflow for:
- **Researching** MTG cards using Scryfall integration
- **Building** competitive deck lists in MTG Arena format
- **Testing** deck strategies with simulated gameplay
- **Organizing** decks by format and development stage
- **Analyzing** meta positioning and matchups

## 🛠️ Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed
- Basic familiarity with Magic: The Gathering
- MTG Arena account (for importing final deck lists)

## ⚙️ MCP Server Setup

This repository relies on two key MCP servers for full functionality:

### 1. MTG Server (mcp__mtg-server)
**Purpose**: Deck simulation and testing

**Source**: [artillect/mtg-mcp-servers](https://github.com/artillect/mtg-mcp-servers)

**Installation**:
```bash
# Install the MTG MCP server from GitHub
npm install -g https://github.com/artillect/mtg-mcp-servers.git
```

**Configuration**: Add to your Claude Code MCP settings:
```json
{
  "mtg-server": {
    "command": "mtg-mcp-server",
    "args": []
  }
}
```

**Key Functions**:
- `upload_deck`: Import deck lists for testing
- `draw_card`: Simulate card draws
- `play_card`: Test gameplay scenarios
- `view_hand`: Check current hand state
- `mulligan`: Test opening hands
- `view_deck_stats`: Analyze deck composition

### 2. Scryfall Server (mcp__scryfall)
**Purpose**: Card research and discovery

**Source**: [artillect/mtg-mcp-servers](https://github.com/artillect/mtg-mcp-servers)

**Installation**:
```bash
# Install the Scryfall MCP server from GitHub
npm install -g https://github.com/artillect/mtg-mcp-servers.git
```

**Configuration**: Add to your Claude Code MCP settings:
```json
{
  "scryfall": {
    "command": "scryfall-mcp-server",
    "args": []
  }
}
```

**Key Functions**:
- `search_cards`: Find cards by complex queries
- `get_card_by_name`: Get specific card details
- `get_random_card`: Discover new cards for inspiration

## 📁 Repository Structure

```
magic_decks/
├── README.md              # This file
├── CLAUDE.md              # Claude Code project instructions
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

### 2. Start Claude Code Session
```bash
# Navigate to the project directory
cd magic_decks

# Start Claude Code
claude-code

# Or start with specific context
claude-code --resume
```

### 3. Begin Deck Development
Ask Claude to help with:
```
"Help me build a competitive Standard deck for the current meta"
"Research cards for a Boros aggro strategy"
"Test this deck list and analyze its performance"
```

## 📋 Deck Development Workflow

### 1. Research Phase
```
"Search for Standard-legal cards with equipment synergies"
"What's the current meta like for Standard BO1?"
"Find cards similar to Lightning Bolt in current Standard"
```

### 2. Initial Build
- Create draft in `brewing/` directory
- Use descriptive naming: `boros_equipment_aggro_v1.txt`
- Follow MTG Arena import format (see Format Guide below)

### 3. Testing Phase
```
"Upload this deck to the MTG server for testing"
"Simulate some opening hands"
"Test how this deck performs against aggro"
```

### 4. Refinement
- Iterate based on testing results
- Adjust mana curve and synergies
- Consider meta positioning

### 5. Finalization
- Move completed decks to appropriate format folder
- Document strategy and sideboard plans
- Test in MTG Arena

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

## 🎯 Example Commands

### Card Research
```
"Search for Standard equipment that costs 2 mana or less"
"Find creatures that synergize with artifacts"
"What are the current tier 1 Standard decks?"
```

### Deck Building
```
"Build a competitive Mono Red aggro deck for Standard BO1"
"Help me optimize this mana base for a 3-color deck"
"What sideboard cards should I include for the current meta?"
```

### Testing & Analysis
```
"Upload this deck and test some opening hands"
"How does this deck match up against Mono White?"
"Simulate playing this deck against control strategies"
```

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

### Claude Code Integration
- **Be specific** in your requests
- **Ask for testing** after major changes
- **Request meta analysis** for competitive decks
- **Use iterative refinement** based on feedback

## 🐛 Troubleshooting

### MTG Arena Import Fails
- **Check for inline comments** - remove all `//` and `#` within deck list
- **Verify card names** are exact (including spaces)
- **Ensure proper format** with "Deck" header
- **Use blank line** to separate sideboard

### MCP Server Issues
- **Verify installation** of required servers
- **Check Claude Code configuration** 
- **Restart Claude Code** if servers aren't responding
- **Review server logs** for error messages

### Card Legality Problems
- **Use Scryfall queries** with `f:standard` for format verification
- **Check ban lists** regularly
- **Verify set rotation** dates
- **Double-check new releases**

## 📚 Resources

- [MTG Arena](https://magic.wizards.com/en/mtgarena) - Official client
- [Scryfall](https://scryfall.com/) - Card database and search
- [MTGGoldfish](https://www.mtggoldfish.com/) - Meta analysis and decklists
- [EDHREC](https://edhrec.com/) - Commander deck building
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code) - Official guides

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

*Use Claude Code to turn your deck ideas into tournament-winning realities.*