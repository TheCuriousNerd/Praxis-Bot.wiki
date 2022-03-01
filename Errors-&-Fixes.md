Sometimes Docker or other stuff can get weird if you mess with it too much, (especially in a dev environment)<br>
here is how to fix those issues.

# Errors and their Fixes

## Duplicate Networks Error:
Duplicate praxis_bot Docker networks preventing launch or shutdown.

## Duplicate Networks Fix:
run `docker network prune`
Then you will be able to stop the affected containers and be able to restart.