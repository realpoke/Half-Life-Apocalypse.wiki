#Custom hooks

- RoundStart
This hook runs when the game state is zero and players have voted to start by hitting `F4`.

- RoundEnd
This is run when the round ends, it has one argument.
This argument returns a integer as `0`, `1` or `2`.
 0. Is mission failed.
 1. Is mission successfully completed.
 2. Is if the players rtv'ed.