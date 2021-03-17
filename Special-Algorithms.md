The pilot executes several special algorithms for different tasks, described in the sections below.

## Adler32 checksum

The checksum is calculated after a stage-in or before stage-out followed by verification against a known number. The Adler32 checksum algorithm is implemented in the pilot since it is normally not available as a command on the worker nodes. The algorithm is standard, with the addition that the pilot makes sure that the returned string is always eight characters long, i.e. it fills the leading part with zeros (e.g. '3d' -> '0000003d').

## Looping job

A job is considered to be looping if it has not updated any files in the job's working directory within the specified time. The pilot uses internal time limits, checked against externally defined limits; the internal limit is only used if the external limit is smaller. Currently the maxCpuCount value (in seconds) from the job definition is used as the external value. The internal limits are: 3h for user jobs, 12h for production jobs.

## Memory leaks

The pilot monitors the payload for possible memory leakage, if it has access to memory values returned by an external memory monitor tool. ATLAS currently uses the prmon tool. The pilot fits the PSS+SWAP values versus time. The slope gives a measure of the leakage rate. Tails are removed and the Chi2 is also calculated.