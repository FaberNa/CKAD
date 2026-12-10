# Rolling Update and Rollback

## Prerequisites

A practice cluster with `kubectl` configured and access to public NGINX images.

## Tasks

1. Create a namespace named `ckad-rollout` and a Deployment named `web` with two replicas of `nginx:1.27-alpine`.
2. Update the Deployment to `nginx:1.28-alpine` and wait for the rollout to finish.
3. Roll back to the previous revision and wait for the rollback to finish.

## Verification

After each rollout, check that both replicas are available and that the Deployment's Pods use the expected image. When you finish, delete the namespace created for this exercise and record your time and result in [PROGRESS.md](../../../PROGRESS.md).
