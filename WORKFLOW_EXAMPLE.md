# MCP Server Workflow Example

This demonstrates how to use Scryfall and MTG Server together for deck building.

## Step 1: Research Cards with Scryfall

```
# Search for specific cards
mcp__scryfall__search_cards("lightning bolt")
mcp__scryfall__search_cards("monastery swiftspear")

# Get random cards from format
mcp__scryfall__get_random_card("format:standard")

# Get specific card details
mcp__scryfall__get_card_by_name("Lightning Bolt")
```

**Results:**
- Lightning Bolt: {R}, Instant, 3 damage to any target
- Monastery Swiftspear: {R}, 1/2 Human Monk with haste and prowess
- Both legal in multiple formats including Historic and Timeless

## Step 2: Build Initial Deck List

Create deck list in MTG Arena format and save to brewing/ directory:

```
// Sample Red Aggro Deck
4 Lightning Bolt
4 Monastery Swiftspear
// ... rest of deck
```

## Step 3: Test with MTG Server

```
# Upload deck to server
mcp__mtg-server__upload_deck(deck_list)

# Check deck statistics
mcp__mtg-server__view_deck_stats()
# Result: 60 main deck cards, 15 sideboard cards

# Test opening hands
mcp__mtg-server__draw_card(7)
# Result: Arid Mesa, Mountain, Price of Progress, Mountain, Lightning Strike, Lightning Strike, Mountain

# Simulate gameplay
mcp__mtg-server__play_card("Lightning Strike")
mcp__mtg-server__view_hand()
```

## Step 4: Iterate and Refine

Based on testing results:
1. **Good**: Reasonable land/spell ratio in opening hand
2. **Consider**: Testing more opening hands for consistency
3. **Research**: Additional red aggro options with Scryfall
4. **Next**: Move to completed/ when performance is consistent

## Step 5: Documentation

Document testing results in deck file:
- Opening hand scenarios
- Key interactions
- Performance notes
- Sideboard strategies

## Tools Summary

**Scryfall MCP Server:**
- `search_cards`: Find cards by query
- `get_random_card`: Discover new options  
- `get_card_by_name`: Get specific details

**MTG MCP Server:**
- `upload_deck`: Load deck for testing
- `view_deck_stats`: Check composition
- `draw_card`: Simulate draws
- `play_card`: Test gameplay
- `view_hand`: Check current state
- `mulligan`: Test opening hands