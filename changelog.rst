Changelog
=========

Version 0.0.3 (November 28, 2026)
---------------------------------

**Added**

- Variants: pot-limit Omaha hold 'em high/low-split eight or better (``PO/8``), pot-limit five card Omaha hold 'em high/low-split eight or better, also known as Big O (``P5O/8``), and the bomb pots of these and of no-limit Texas hold 'em and pot-limit Omaha hold 'em (``NTBP``, ``POBP``, ``POBP/8``, and ``P5OBP/8``).
- Optional field: ``starting_board_count``, for multi-board hands such as double-board bomb pots.
- An example double-board bomb pot.
- Optional fields for betting rules that differ from the variant's usual ones: ``max_completion_betting_or_raising_count``, ``open_pair_big_betting_status``, ``full_blind_or_straddle_status``, and ``pot_limit_overbetting_status``.

Version 0.0.2 (December 26, 2024)
----------------------------------

**Added**

- Example ``pokerkit`` usage for bulk PHH file reading and writing.

Version 0.0.1 (September 19, 2024)
----------------------------------

**Added**

- Optional fields: ``venue``, ``time_zone_abbreviation``, ``winnings``, ``currency_symbol``.

**Changed**

- Improved description of showdown actions.
- Add ``String`` native TOML type as valid type for ``hand`` and ``table`` optional fields.

Version 0.0.0 (April 5, 2024)
-----------------------------

**Initial Release**
