*(mechanic from Entropy)*

**Suits can be levelled up** to increase the amount of chips and/or mult they give. This is done via the function `Spectrallib.level_suit(suit, card, level_amt, chips_override, mult, instant, display_all)`; information about this function can be found in its corresponding section.

When a suit is levelled up, its level and bonus information can be found on a card of said suit.

Consumables that define `level_suit` (a suit's key) in its `config` table will level up the corresponding suit. This is analogous to defining `hand_type` for Planet Cards.

# The levelling function

## `Spectrallib.level_suit(suit, card, level_amt, chips_override, mult, instant, display_all) -> nil`
Levels up a suit. The parameters are as follows:
- `suit` - The suit's key. If `suit == 'suitless'`, the "pseudosuit" that suitless cards are associated with will be levelled up; then suitless cards gain bonus chips/mult.
- `card` - The card responsible for the level-up; used in some animations.
- `level_amt` - Optional: The number of levels to add to the suit.
- `chips_override` - Optional: If specified, chips on a suit will increase by this amount instead of the default 10.
- `mult` - Optional: If specified, mult on a suit will increase by this amount instead of the default 0.
- `instant` - Optional: If true, no animation plays.
- `display_all` - Optional: If true, parameters with an increase of 0 (i.e. `chips_override = 0`) will *not* be displayed as "...".

# Card methods

## `Card:get_suit_bonus() -> number`
Get the total amount of bonus chips from all of the card's suits (that is, multi-suits are recognized).

## `Card:get_suit_mult() -> number`
Get the total amount of bonus mult from all of the card's suits (that is, multi-suits are recognized).

## `Card:get_suit_bonus_table() -> table`
This method returns a list of tables of the following form:

```lua
{
	key = string, -- Suit's key
	loc_key = string, -- Suit's localization key
	level = number, -- Suit's level
	chips = number, -- Suit's bonus chips
	mult = number, -- Suit's bonus mult
}
```

The aforementioned table is made for each of the card's suits (that is, multi-suits are recognized).

# Hooks

This API hooks the following functions:
- `Card:get_chip_bonus` - Also counts bonus chips from any of the card's suits.
- `Card:get_chip_mult` - Also counts bonus mult from any of the card's suits.
- `Card:use_consumeable` - If a consumable defines `level_suit`, which is a suit's key, in its config table, level up the corresponding suit when used.