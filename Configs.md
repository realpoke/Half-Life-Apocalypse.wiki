#Config file variables

**Movement**
- hla.Settings[ "RunSpeed" ] = `integer`
- hla.Settings[ "WalkSpeed" ] = `integer`
- hla.Settings[ "JumpSpeed" ] = `integer`
- hla.Settings[ "DuckSpeed" ] = `float`
- hla.Settings[ "UnDuckSpeed" ] = `float`

**Round start voting**
- hla.Settings[ "iVoted" ] = `table`
- hla.Settings[ "iVotedRTV" ] = `table`
- hla.Settings[ "fProcentVote" ] = `float`

**Teams**
- hla.Settings[ "Team1N" ] = `string`
- hla.Settings[ "Team1C" ] = `Color()`
- hla.Settings[ "Team2N" ] = `string`
- hla.Settings[ "Team2C" ] = `Color()`


**Game state**
- hla.Settings[ "GameState" ] = `integer` `0:warmup, 1:restarting, 2:running, 3:changing map`

#Playermodels file variables

**Name**
- `hla.PModels[ <string> ]`

You put the name of the class where it says `<string>` as a `string`.

**Model**

In the table you put `model` and that needs to be equal to a `string`.

This will be the model the class uses