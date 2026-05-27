# Runbook docs

## What was done

1. ssh'd into the ec2 instance 
2. cloned the repo and checked out to branch
3. Deployed it as is with Helm
4. used kubectl get pods and describe to see what's broken
5. Fixed port, tag, and replicaCount in values.yaml
6. redeployed and validated it's running
7. docs

## Assumptions / Tradeoffs
- assumed that the replicaCount should be set to 2
- assumed 80 was the correct port 
- assumed nginx tag was acceptable 

- fixed port in values.yaml rather than modyfing template directly
- used helm upgrade --isntall rather than kubectl apply directory to stay consistent with how the chart was originally deployed

## Test / Validation steps
- tested it multiple times by running get pods and describe each time a change was made to the conf file until it no longer showed errors
- `kubectl get pods` -> all pods show STATUS: Running, READY: 1/1
- `kubectl describe pod <name>` -> Events show no warnings or failures 
## Recommendation / follow up for other engineers
- Pin image to a specific digest rather than  tag for immutability
- Add resource limit to values.yaml to prevent runaway containers
- Consider adding a Notes.txt to the chart documenting expected port and replica definition

