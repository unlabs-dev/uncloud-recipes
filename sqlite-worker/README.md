# Keep a background job through a container replacement

Queue a stock forecast, replace the container before it can run, then read the
result from the replacement. The submitting process can exit as soon as the
job is saved. The worker runs on one machine with no published ports.

The Dockerfile uses the `@primitivesystemsdev/first-worker` npm package to generate a small
TypeScript example. Only `first-job/state/` goes on the volume. The code
and sample input stay in the image. `x-machines` keeps the single replica on
the machine with the SQLite file. `stop-first` prevents overlapping workers.

## Save the job

Use a test cluster with persistent storage. From this directory, pick a
machine that matches your local Docker builder's architecture. Stop on
errors. Check that
the service `stock-forecast` and volume `stock-forecast-state` are unused.

```sh
uc machine ls
uc ls
uc volume ls
```

Replace `machine-1` with that machine's name. The setup override runs
`sleep infinity` in place of the worker so the job will stay pending.

```sh
export REPORT_MACHINE=machine-1
uc volume create stock-forecast-state -m "$REPORT_MACHINE" &&
  uc deploy -f compose.yaml -f setup.yaml
uc inspect stock-forecast
uc exec -T stock-forecast cat forecast.ts sample.json first-job/job.json
```

Check the machine and note the container ID. Review the calculation and
sample. Prepare the queue once, only on this new volume. The first command
checks that the state directory is a mount before creating the queue.

```sh
uc exec -T stock-forecast grep -q ' /app/first-job/state ' /proc/self/mountinfo &&
  uc exec -T stock-forecast node first-job/worker.mjs prepare-state
```

After `{"status":"prepared"}`, save the sample.

```sh
uc exec -T stock-forecast node first-job/worker.mjs request demo-1 --input-file sample.json
uc exec -T stock-forecast node first-job/worker.mjs confirm demo-1 --input-file sample.json
```

Both commands should report `pending`. If you lose the first reply, run only
`confirm`. It checks the ID and exact input bytes without submitting work.

## Replace the container

Drop the setup override. Uncloud reuses the image on the same machine and
starts its usual worker command. Check that the container ID changed.

```sh
uc deploy -f compose.yaml --no-build
uc inspect stock-forecast
uc exec -T stock-forecast node first-job/worker.mjs confirm demo-1 --input-file sample.json
```

If the status is `pending`, repeat just the `confirm` command. Use
`uc logs stock-forecast` to check on the worker. Stop on a conflict or an
error. Once `demo-1` reports `succeeded`, read the saved result.

```sh
uc exec -T stock-forecast node first-job/worker.mjs result-checked demo-1 --input-file sample.json
```

Expect `{"trials":10000,"stockouts":623,"totalShortfall":9774}`. In 623 of
the simulated months, demand exceeded the 350 units on hand.

## Try a different stock level

The worker keeps polling, so you can submit another job from your computer.
Save `{"seed":2026,"stock":375,"trials":10000}` in a new local `stock.json`.
Keep that file unchanged for the result check.

```sh
uc exec -T stock-forecast node first-job/worker.mjs request demo-2 < stock.json
uc exec -T stock-forecast node first-job/worker.mjs confirm demo-2 < stock.json
```

Repeat only the second command if the job is pending or the reply gets
lost. Once `demo-2` reports `succeeded`, check the result.

```sh
uc exec -T stock-forecast node first-job/worker.mjs result-checked demo-2 < stock.json
```

With the same simulated demand, 25 more units bring stockouts down to 116.

## Restarts and cleanup

Keep the same image, machine and volume. Never run `prepare-state` on
restart. If the queue is missing, stop and restore the original volume.
An interrupted job may run again, so use repeatable calculations without
external effects. Losing the machine can lose the queue.

To stop this demo, run `uc rm stock-forecast`. The named volume remains.
