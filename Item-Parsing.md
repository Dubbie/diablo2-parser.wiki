# Item Parsing

This page describes the item parsing process within the Diablo 2 Parser, detailing how item data is extracted from the game's files and structured for use in the application.

## Overview of Item Parsing

The item parsing functionality is designed to handle data from the game's `.txt` files. These files contain tab-separated tables with various attributes associated with items.

## Parsing Process

The parsing process involves several steps:

1. **Input Validation**: Ensure that the input files are in the correct format and accessible.

2. **Data Extraction**:
   - Read the contents of the `.txt` files.
   - Extract relevant attributes for each item, including:
     - Name
     - Type
     - Base stats (e.g., damage, defense)
     - Modifiers

3. **Data Structuring**:
   - Organize the extracted data into a structured format using Laravel Models for easy access within the application.
   - Ensure that all attributes are correctly mapped with relations where possible.

### Example Seeder

The parsing is done by Seeders found in `database\seeders\`. These seeders extend the `FromFileSeeder` class.  
Here is an example, seeding the Stat models, from the `ItemStatCosts.txt`.

```php
namespace Database\Seeders;

use App\Models\Stat;
use Illuminate\Support\Facades\DB;

class StatSeeder extends FromFileSeeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        $statIds = Stat::pluck('stat')->toArray();

        foreach ($statIds as $statId) {
            $stat = Stat::find($statId);
            $stat->delete();
        }

        $data = $this->readFile('app/ItemStatCost.txt');

        $this->createData($data);
    }

    private function createData(array $data): void
    {
        $operations = [];
        $maxStatData = [];

        // Main loop, create all stats first
        foreach ($data as $row) {
            $statData = [
                'stat' => $this->getActualValue($row['Stat']),
                'id' => $this->getActualValue($row['ID']),
                'direct' => $this->getActualValue($row['direct'], true),
                'max_stat' => $this->getActualValue($row['maxstat']),
                'item_specific' => $this->getActualValue($row['itemspecific'], true),
                'damage_related' => $this->getActualValue($row['damagerelated'], true),
            ];

            // Update max stats after we are done with main loop
            $maxStatData[] = [
                'stat' => $statData['stat'],
                'max_stat' => $statData['max_stat'],
            ];
            unset($statData['max_stat']);

            // Create stat
            $stat = Stat::create($statData);

            // Create operations
            for ($i = 1; $i <= 3; $i++) {
                $opData = [
                    'stat' => $stat->stat,
                    'operation' => $this->getActualValue($row['op']),
                    'parameter' => $this->getActualValue($row['op param']),
                    'base' => $this->getActualValue($row["op base"]),
                    'affected_stat' => $this->getActualValue($row["op stat{$i}"]),
                ];

                // Do these after we have created all the stats
                if ($opData['operation'] && $opData['affected_stat']) {
                    $operations[] = $opData;
                }
            }

            // Create description
            $descriptionData = [
                'stat' => $stat->stat,
                'priority' => $this->getActualValue($row['descpriority']),
                'function' => $this->getActualValue($row['descfunc']),
                'value' => $this->getActualValue($row['descval']),
                'positive_code' => $this->getActualValue($row['descstrpos']),
                'negative_code' => $this->getActualValue($row['descstrneg']),
                'extra_code' => $this->getActualValue($row['descstr2']),
                'positive' => $this->getTranslatedValue($row['descstrpos']),
                'negative' => $this->getTranslatedValue($row['descstrneg']),
                'extra' => $this->getTranslatedValue($row['descstr2']),
                'group' => $this->getActualValue($row['dgrp']),
                'group_function' => $this->getActualValue($row['dgrpfunc']),
                'group_value' => $this->getActualValue($row['dgrpval']),
                'group_positive_code' => $this->getActualValue($row['dgrpstrpos']),
                'group_negative_code' => $this->getActualValue($row['dgrpstrneg']),
                'group_extra_code' => $this->getActualValue($row['dgrpstr2']),
                'group_positive' => $this->getTranslatedValue($row['dgrpstrpos']),
                'group_negative' => $this->getTranslatedValue($row['dgrpstrneg']),
                'group_extra' => $this->getTranslatedValue($row['dgrpstr2']),
            ];

            // Add descriptions
            $stat->description()->create($descriptionData);

            $this->command->info("Created stat: {$stat->stat}");
        }

        // Create operations
        DB::table('stat_operations')->insert($operations);

        // Create max stats
        foreach ($maxStatData as $data) {
            Stat::where('stat', $data['stat'])->update(['max_stat' => $data['max_stat']]);
        }
    }
}
```
