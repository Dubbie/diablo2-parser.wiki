# Technical Documentation

This page provides comprehensive technical information about the inner workings of the Diablo 2 Parser.

## Overview of the Architecture

The Diablo 2 Parser employs a modular architecture comprised of the following main components:

- **Frontend**: Developed using Vue.js, the frontend manages the user interface and user interactions.
- **Backend**: Responsible for parsing items and managing data, the backend interacts with the frontend primarily through APIs.
- **Database**: Stores user data, character builds, and item information.

## Item Parsing Logic

### Input Format

Items are parsed from the game's `.txt` files, which are structured as tab-separated tables.

### Parsing Process

1. **Input Validation**: Validate the incoming data format to ensure integrity.
2. **Data Extraction**: Extract relevant item attributes, including name, type, and statistics.
3. **Data Structuring**: Organize the parsed data into a structured format suitable for application use.

## Displaying Item Stats

Once items are parsed, the application displays their stats in a user-friendly manner. This process involves several critical mapping steps to translate the raw data into usable information:

1. **Mapping Properties to Mapped Properties**  
   The properties of items can be inconsistent in the game. Initially, properties are mapped without their corresponding stats. Additionally, some properties are corrected if they are associated with incorrect stats by default. At the end of this initial mapping phase, we obtain an array of **Mapped Properties**.

2. **Mapping Mapped Properties to Modifiers**  
   The Mapped Properties are subsequently converted into Mapped Stats, which include specific ranges and values tied to a Stat defined in the game. These Stats are sourced from the `ItemStatCosts.txt`.

3. **Mapping Modifiers to Custom Modifiers**  
   Certain Modifiers necessitate additional mappings to accurately reflect the relevant stats on items. Examples include:
   - "Adds [min-max] Damage"
   - "All Resistances +[value]"

## Calculating Base Stats

Most items possess base stats, such as One-Hand Damage, Defense, and Required Level. These stats are subject to modification based on item attributes. When editing an item being added to a build, the `ItemEditor.vue` component performs calculations using Vue Composables. Each time a modifier or base stat is altered, the calculations are re-evaluated. Upon finalizing the item for your build, the calculated stats are incorporated into the item itself.

## Displaying Final Stats

Final stats are computed based on the equipped items and various other factors. This calculation is currently handled within the `CharacterStats.vue` component.

## Additional Resources

- [Vue.js Documentation](https://vuejs.org/v2/guide/)
- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Express.js Documentation](https://expressjs.com/)
