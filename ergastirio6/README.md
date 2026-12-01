# Εργαστήριο 6 – Φανάρι λεωφόρου Λ / δρόμου Δ

Άνοιγμα: Logisim → File → Open → `fanari_lab6.circ`

- Είσοδοι: A, B (δρόμος Δ), C, D (λεωφόρος Λ). 1 = λωρίδα κατειλημμένη.
- F = A'B' + (AB)'(C+D) + CD  → Λ πράσινο / Δ κόκκινο
- F' → Λ κόκκινο / Δ πράσινο

Υλοποίηση μόνο με NOR (74HC02), NAND (74HC00), NOT (74HC04):

| Πύλη | Τύπος | Είσοδοι | Έξοδος |
|---|---|---|---|
| G1 | NOR | A, B | A'B' |
| G2 | NAND | A, B | (AB)' |
| G3 | NOT | G2 | AB |
| G4 | NOR | C, D | (C+D)' |
| G5 | NOR | G3, G4 | (AB)'(C+D) |
| G6 | NAND | C, D | (CD)' |
| G7 | NOR | G1, G5 | (A'B' + G5)' |
| G8 | NAND | G7, G6 | F |
| G9 | NOT | F | F' |

Έλεγχος: Project → Analyze Circuit → Table
