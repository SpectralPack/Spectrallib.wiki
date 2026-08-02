# API Documentation: Spectrallib.BonusEffect
This class adds an easy way to define and add arbitrary extra effects to cards via simple functions.

- **Required Parameters**
   - `key`
- **Optional Parameters**
   - `attributes` A table of SMODS.Attribute keys or aliases. The card that a BonusEffect is applied to will be considered to have these attributes

## API Methods
In all of these functions, `eff_table` is the effect table for the relevant bonus. It always holds at least a `key` and `config` field. `config` should be used as an equivalent to `Card.ability`
- `calculate(self, card, eff_table, context)` [(reference)](https://github.com/Steamodded/smods/wiki/Calculate-Functions)
- `on_apply(self, card, eff_table)`
   - Run code when this bonus is applied and before any other functions for this bonus are run
   - Recommended for setting default values when an expected value isnt provided
- `on_remove(self, card, eff_table)`
   - Run code when this bonus is removed. Runs *before* `remove_from_deck`
- `add_to_deck(self, card, eff_table)`
   - Modify game state when a card with this bonus is obtained, or when it is applied to an already owned card
- `remove_from_deck(self, card, eff_table)`
   - Modify game state when a card with this bonus is removed, or when it is removed from an owned card
- `loc_vars(self, info_queue, card, eff_table)` [(reference)](https://github.com/Steamodded/smods/wiki/Localization#Localization-functions)
   - Note that `card` is a table holding only an `ability` field rather than a `Card` for vanilla objects
- `has_attribute(self, card, eff_table, attribute)`
   - Return `true` if the card should be considered to have the given attribute
   - Use when attributes may differ depending on the bonus effect's config

## Util methods
- `Spectrallib.add_bonus_effect(card, key, config, forced_index)`
   - Appends a bonus effect table with given `config` to the end of `card.ability.slib_bonus_effects`
   - If `forced_index` is given, inserts the table at the given index instead. Ignored if out of range
   - It is recommended to not indiscriminately add random bonus effects to cards, as some may expect additional values outside of `extra`
- `Spectrallib.remove_bonus_effect(card, index)`
   - Removes the bonus effect table at the given index. If the index is out of range, does nothing.

## Other Notes
- Bonus effects will inherit blueprint and forcetrigger compatibility from the base card
   - This means that bonus effects will not be copyable/forcetriggerable if the same is the case for the applied card
   - This also means that bonus effects *always* need to do `context.blueprint` checks where needed, as they do not get a `blueprint_compat` field themselves