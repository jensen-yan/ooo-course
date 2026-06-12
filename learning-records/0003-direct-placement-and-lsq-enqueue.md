# Direct placement and LSQ enqueue understanding

The user now understands that ROB enqueue must preserve program order and can be limited by LQ/SQ space, so an 8-wide rename group may not all enter in one cycle. A previous misconception was corrected: load/store instructions allocate LSQ identity before issue, alongside ROB/IQ placement at the Rename/direct-placement boundary in current KMHV3, rather than only entering LSQ after issue.
