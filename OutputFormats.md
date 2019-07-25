UrMoAC generates different types of results, to be exact, the following ones:
* O/D output: a simple

The outputs are described in-depth in the following.

# O/D output
This output is enabled using the --!!! option.
The generated database table has the following format:

| Column Name | Type | Content |
| ---- | ---- | ---- |
| fid | bigint| The ID of the source object |
| sid | bigint| The ID of the destination object |
| avg_distance | real| The average distance between the source and the origin |
| avg_tt | real| The average travel time to get from the source to the origin |
| avg_num | real| The average number of collected destinations |
| avg_value | real| The average value of the collected destinations |

# extended O/D output
This output is enabled using the --!!! option.
The generated database table has the following format:

| Column Name | Type | Content |
| ---- | ---- | ---- |
| fid | bigint| The ID of the source object |
| sid | bigint| The ID of the destination object |
| avg_distance | real| The average distance between the source and the origin |
| avg_tt | real | The average travel time to get from the source to the origin |
| avg_v | real | The average velocity when travelling from the source to the destination |
| avg_num | real | The average number of collected destinations |
| avg_value | real | The average value of the collected destinations |
| avg_kcal | real | The average kilocalories consumed when travelling from the source to the destination |
| avg_price | real | The average price of travelling from the source to the destination |
| avg_co2 | real | The average CO2 emissions emitted when travelling from the source to the destination |
| avg_interchanges | real | The average number of interchanges when travelling from the source to the destination |
| avg_access | real | The average access time!!! |
| avg_egress | real | The average egress time!!! |
| avg_waiting_time | real | The average waiting time for the next public transport connection |
| avg_init_waiting_time | real | The average initial waiting time for the first public transport connection |
| avg_pt_interchange_time | real | The average time needed to change between different public transport lines |

# extended O/D output
This output is enabled using the --!!! option.
The generated database table has the following format:

| Column Name | Type | Content |
| ---- | ---- | ---- |
| fid | bigint| The ID of the source object |
| sid | bigint| The ID of the destination object |
| avg_distance | real| The average distance between the source and the origin |
| avg_tt | real | The average travel time to get from the source to the origin |
| avg_v | real | The average velocity when travelling from the source to the destination |
| avg_num | real | The average number of collected destinations |
| avg_value | real | The average value of the collected destinations |
| avg_kcal | real | The average kilocalories consumed when travelling from the source to the destination |
| avg_price | real | The average price of travelling from the source to the destination |
| avg_co2 | real | The average CO2 emissions emitted when travelling from the source to the destination |
| avg_interchanges | real | The average number of interchanges when travelling from the source to the destination |
| avg_access | real | The average access time!!! |
| avg_egress | real | The average egress time!!! |
| avg_waiting_time | real | The average waiting time for the next public transport connection |
| avg_init_waiting_time | real | The average initial waiting time for the first public transport connection |
| avg_pt_interchange_time | real | The average time needed to change between different public transport lines |
