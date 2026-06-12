# Pipeline map and KMHV3 dispatch correction

The user has completed the first conceptual pipeline lesson and answered its retrieval questions. They also corrected an important implementation nuance: current KMHV3 removes the dedicated Dispatch pipeline stage / dispatchQueue, so future lessons should distinguish the conceptual dispatch action from an actual pipeline stage; this matters because deleting that stage can reduce flush penalty by one cycle.
