Separate functionality into two clusters:
- The writelite cluster, which just handles the data, run by a leader (all reads and writes are done by the leader)
- The shunt cluster, which is stateless and has a leader (heartbeats, then an election happens to choose a leader when leader dies)
