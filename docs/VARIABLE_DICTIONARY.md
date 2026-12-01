# PLC-to-SQL variable dictionary

The Node-RED mapping and the exported TIA Portal `DB_Variables_NodeRed [DB29]` documentation provide the evidence for this list. All 57 values are represented as Siemens `Int` values with an initial value of 0 and are read in the order below from `DB29,INT0.57`. Byte offsets advance by two.

| Index | DB29 byte offset | Variable |
| ---: | ---: | --- |
| 1 | 0 | `Tiempo_Banda_Entrada_Azul` |
| 2 | 2 | `Tiempo_Banda_Entrada_Verde` |
| 3 | 4 | `Piezas_mecanizadas_Verde` |
| 4 | 6 | `Piezas_mecanizadas_Azul` |
| 5 | 8 | `Tiempo_Banda_Salida_Azul` |
| 6 | 10 | `Tiempo_Banda_Salida_Verde` |
| 7 | 12 | `Tiempo_Banda_1_1` |
| 8 | 14 | `Tiempo_Banda_1_2` |
| 9 | 16 | `Pusher_Azul` |
| 10 | 18 | `Pusher_Malas` |
| 11 | 20 | `Tiempo_Banda_1_3` |
| 12 | 22 | `Tiempo_Banda_1_5` |
| 13 | 24 | `Posicionador_Clamp_Verde` |
| 14 | 26 | `Posicionador_Clamp_Azul` |
| 15 | 28 | `Posicionador_Rise_Verde` |
| 16 | 30 | `Posicionador_Rise_Azul` |
| 17 | 32 | `PP_Box_Detected_Verde` |
| 18 | 34 | `PP_Box_Detected_Azul` |
| 19 | 36 | `Pallets_Verdes` |
| 20 | 38 | `Pallets_Azules` |
| 21 | 40 | `PP_Grab_Verde` |
| 22 | 42 | `PP_Grab_Azul` |
| 23 | 44 | `PP_Y_Verde` |
| 24 | 46 | `PP_X_Verde` |
| 25 | 48 | `PP_Z_Verde` |
| 26 | 50 | `PP_Y_Azul` |
| 27 | 52 | `PP_X_Azul` |
| 28 | 54 | `PP_Z_Azul` |
| 29 | 56 | `Tiempo_Banda_1_9` |
| 30 | 58 | `Tiempo_Banda_2_0` |
| 31 | 60 | `Tiempo_Banda_2_1` |
| 32 | 62 | `Tiempo_Banda_2_2` |
| 33 | 64 | `Tiempo_Banda_2_3` |
| 34 | 66 | `Tiempo_Banda_2_4` |
| 35 | 68 | `TT_Turn_Verde` |
| 36 | 70 | `TT_Turn_Azul` |
| 37 | 72 | `TT_Roll_1_Verde` |
| 38 | 74 | `TT_Roll_2_Verde` |
| 39 | 76 | `TT_Roll_1_Azul` |
| 40 | 78 | `Tiempo_Banda_1_4` |
| 41 | 80 | `Tiempo_Banda_1_6` |
| 42 | 82 | `Tiempo_Banda_1_7` |
| 43 | 84 | `Tiempo_Banda_1_8` |
| 44 | 86 | `Stacker_Pallets_Verde` |
| 45 | 88 | `Stacker_Pallets_Azul` |
| 46 | 90 | `Stacker_Lift_Verde` |
| 47 | 92 | `Stacker_Lift_Azul` |
| 48 | 94 | `Stacker_Right_Verde` |
| 49 | 96 | `Stacker_Right_Azul` |
| 50 | 98 | `Stacker_Moving_X_Verde` |
| 51 | 100 | `Stacker_Moving_X_Azul` |
| 52 | 102 | `Stacker_Moving_Z_Verde` |
| 53 | 104 | `Stacker_Moving_Z_Azul` |
| 54 | 106 | `Stacker_Left_Verde` |
| 55 | 108 | `Stacker_Left_Azul` |
| 56 | 110 | `Piezas_Paletizadas_Verde` |
| 57 | 112 | `Piezas_Paletizadas_Azul` |

The identifiers are preserved exactly as used by the Node-RED-to-SQL mapping. Their names indicate their operational role, but the repository does not define engineering units for every counter or accumulated-time field; consult the PLC blocks and experiment protocol before interpreting magnitudes.
