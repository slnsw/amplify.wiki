- You can set the `Transcript consensus number` dynamically from the Institutions edits page

Calculation for `complete` state will be done as follows. 

- Get the number of edits
- checked the edits are 50% over the consensus number set for the institutions. 

E.g 

Edit x represents each edit done by a user and the status at that point is defined in within `()`

when `consensus number` is set to 2
- edit 1 (pending)
- edit 2 (pending)
- edit 1 (completed)

when `consensus number` is set to 5
- edit 1 (pending)
- edit 1 (pending)
- edit 2 (pending)
- edit 2 (pending)
- edit 3 (pending)
- edit 2 (completed)
