# Displaying Parsed Stats

This page provides an overview of how item stats are processed and displayed within the Diablo 2 Parser application, detailing the logic and methods used to ensure accurate representation of item stats.

## Overview of Stat Display Logic

Once items are parsed, the next step is to present their stats in a clear and user-friendly format. This involves mapping the raw properties to more understandable representations and ensuring that all relevant modifiers are applied correctly.

## Mapping Process

The stat display process consists of several mapping stages:

### 1. Mapping Raw Properties to Mapped Properties

Raw properties extracted during the parsing phase often require standardization. The mapping process involves:

- **Identifying Raw Properties**: Extract properties that may have inconsistencies or errors.
- **Standardizing Values**: Create a unified structure for properties, ensuring that similar stats are categorized correctly.

**Example**: 
- Raw property: "dmg-norm"
- Mapped property: ["dmg-min", "dmg-max"]

### 2. Mapping Mapped Properties to Modifiers

After mapping raw properties, the next step is to translate mapped properties into modifiers that affect item stats:

- **Defining Modifiers**: Each mapped property may correspond to one or more modifiers that need to be applied to the final stats.
- **Applying Modifiers**: Ensure that all relevant modifiers are factored into the item's final statistics.

### 3. Calculating Final Stats

Final stats are computed by combining base stats with modifiers:

- **Base Stats**: Stats defined in the item data, such as damage or defense.
- **Applied Modifiers**: Modifiers that affect the base stats, such as "+X% Enhanced Damage" or "+X Defense".


### 4. Displaying Stats in the UI

Once final stats are calculated, they are presented in the user interface. This involves:

- **Dynamic Rendering**: Use Vue.js to dynamically update the displayed stats based on user interactions and item changes.
- **User-Friendly Format**: Present stats in a clear format, highlighting important information.

## Error Handling

While displaying stats, various issues may arise, such as:

- **Missing Data**: If certain required stats are not available.
- **Invalid Modifiers**: If a modifier is not applicable to the item.

It’s important to handle these scenarios gracefully, providing users with informative error messages.

## Additional Considerations

- **Modular Design**: The display logic should be modular to facilitate updates as new properties or modifiers are introduced.
