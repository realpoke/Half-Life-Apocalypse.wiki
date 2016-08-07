#Custom hooks

- RoundStart
This hook runs when the game state is zero and players have voted to start by hitting `F4`.

- RoundEnd
This is run when the round ends, it has one argument.
This argument returns a integer as `1`, `2` or `3`.
   1. Is mission failed.
   2. Is mission successfully completed.
   3. Is if the players rtv'ed.
   4. Is if warmup ended.