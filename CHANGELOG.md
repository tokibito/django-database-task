# Changelog

## Unreleased

### Security

- **The Cloud Tasks OIDC handler now checks the token's `email` claim.**
  `create_oidc_auth_handler()` verified Google's signature, the audience and
  the issuer, but not who the token was issued to: any service account in any
  Google Cloud project, the caller's own included, can be given an ID token
  for an arbitrary audience, and the audience is the handler URL, which is no
  secret, so such a token was accepted on every task endpoint. The handler
  now refuses the request with `401` unless the token's `email` equals the
  service account Cloud Tasks signs as and `email_verified` is true, and the
  broker passes its `OIDC_SERVICE_ACCOUNT_EMAIL`, so every bundled backend
  and every `AUTH_HANDLERS` configuration that sets it gets the check with
  no change. Requests from Cloud Tasks carry exactly that account, so
  existing projects need no changes; a deployment that verifies tokens
  without an expected account (neither the argument nor the
  `CLOUD_TASKS_OIDC_SERVICE_ACCOUNT_EMAIL` setting) keeps accepting what it
  accepted. `verify_cloud_tasks_oidc()` takes a `service_account_email`
  argument and reads the same setting.
  ([#74](https://github.com/tokibito/django-database-task/issues/74))

### Added

- **`--max-tasks-jitter J` on `run_database_tasks`.** Each worker adds a
  random number from 0 to J, drawn once when it starts, to `--max-tasks`,
  the way gunicorn's `max_requests_jitter` does, so the workers of
  `--workers N --continuous --max-tasks K` no longer all reach K and restart
  at the same moment. The draw is made by the worker, so every worker and
  every restart gets its own, and from the operating system's random source,
  so a project that seeds `random` does not make them alike; the limit drawn is printed at startup and
  carried as a new `max_tasks` field on `Worker started`. Without
  `--max-tasks` the option is ignored. The default is 0, which leaves
  `--max-tasks` exactly as it was, and the only change to existing output is
  the added log field, so existing projects need no changes.
  ([#64](https://github.com/tokibito/django-database-task/issues/64))
- **A summary of the `--workers` supervisor's state in its log records.**
  When every worker is exiting with an error within ten seconds of starting
  at once, the supervisor logs one `Every worker is failing to start`
  WARNING, since that is a misconfiguration or a dependency being down
  rather than one bad worker, and a `Workers recovered` INFO once a worker
  runs for ten seconds again or exits with code 0. `Supervisor finished`
  gains `restarts` and `abnormal_restarts` next to the `exit_codes` it
  already lists. Added records and fields only: no logger name, message,
  existing field or stdout output changes, so existing projects need no
  changes.
  ([#65](https://github.com/tokibito/django-database-task/issues/65))
- **`pid` and `worker_index` on the worker's log records.** A worker reads
  its index once at startup from the `DJANGO_DATABASE_TASK_WORKER_INDEX`
  environment variable, a whole number of 1 or more, and adds it and its own
  pid to `Worker started`, `Worker finished`, the failed broker receive and
  every task record. Under `--workers` the supervisor sets the variable for
  each worker to its slot, under the names its `Worker process started` and
  `Worker process exited` records already use, so the two sides of one
  host's logs join on `pid`; a process manager can set it the same way, for
  example `%i` in a systemd template unit. A value that is not an index is
  reported and ignored, and a worker without the variable records its `pid`
  and no `worker_index`. Added fields only: no logger name, message or
  existing field changes, so existing projects need no changes.
  ([#65](https://github.com/tokibito/django-database-task/issues/65))
- **`--threads M` on `run_database_tasks`.** The worker runs M tasks at
  once in executor threads while staying one process with one polling
  thread, which still does the fetching, the broker receives and the signal
  handling. The polling load stays at one fetch per `--interval`, a broker
  receive asks for no more messages than there are idle threads, and the
  claim is made by the polling thread with the executor's worker id, so the
  next fetch never hands out the same row. Each thread records its own id
  (`<worker id>-t1` to `-tM`) on the tasks it runs, has a database
  connection of its own, and calls `close_old_connections()` after every
  task. `--max-tasks` counts the tasks handed out, failures are counted
  across the threads, and on `SIGTERM` the tasks in the threads finish
  before the worker exits. The task code must be thread-safe, and the option
  only helps I/O-bound tasks; the README's *`--threads M`* and *Trade-offs*
  sections say what it saves (memory, not connections) and what it costs,
  and the section opens with the advice to prefer processes unless memory
  is the constraint.
  Several threads are refused on SQLite, as several workers are. The default
  is 1, with the loop unchanged, so existing projects need no changes.
  ([#25](https://github.com/tokibito/django-database-task/issues/25))
- **`claim_task()` and `run_claimed_task()` on the backend.** The two steps
  of `DatabaseTaskBackend.run_task()`, which now calls one and then the
  other, so that a worker can claim a task in the thread that fetched it and
  run it in another. `run_task()` itself is unchanged, and so is everything
  that calls it. Existing projects need no changes.
- **`--workers N` on `run_database_tasks`.** The command keeps N worker
  processes running from one invocation. Each worker is the command run
  again without `--workers`, so every other option reaches it unchanged and
  it is the single-process worker it has always been, with its own worker id
  and database connection. With `--continuous` a worker that exits is
  replaced, after a growing delay for one that keeps failing right after
  starting; without it the command exits once every worker has drained the
  queue. `SIGTERM` and `SIGINT` (Ctrl-Break on Windows) are forwarded to the
  workers and waited for within `--shutdown-timeout`, a second signal kills
  them, `SIGTTIN` and `SIGTTOU` add and remove a worker on POSIX, and the exit
  code is decided from what the workers reported, honouring
  `--empty-exit-code` and `--failed-exit-code`. `--max-tasks` with
  `--continuous` replaces a worker after that many tasks, the way gunicorn's
  `max_requests` does. The supervisor, `django_database_task.supervisor`, is
  deliberately small: no liveness check, since a stuck worker is what
  `requeue_stale_database_tasks` is for. It refuses more than one worker on
  SQLite, which has no row locks. The README's new *Running several workers*
  section sets it beside systemd, Kubernetes and supervisord and spells out
  the trade-offs: isolation, memory, CPU, polling load, connections, what
  happens to the workers if the supervisor itself is killed, and what a
  process manager still does better. The default is
  1, the single process the command has always been, so existing projects
  need no changes.
  ([#25](https://github.com/tokibito/django-database-task/issues/25))

### Fixed

- `purge_completed_database_tasks` treated a negative `--days` like
  `--days 0` and deleted every completed task, while
  `purge_completed_tasks()` and the purge endpoint refuse a negative value.
  The command now refuses it with a `CommandError` before it counts or
  deletes anything. `--days 0`, positive values and the default are
  unchanged, so existing projects need no changes; only an invocation with a
  negative `--days` now fails instead of deleting the whole history.
  ([#69](https://github.com/tokibito/django-database-task/issues/69))

## 0.6.0

### Added

- **Windows Server.** `GracefulShutdown` handles `SIGBREAK` on Windows in
  addition to `SIGINT` and `SIGTERM`, so a worker stopped with Ctrl-Break, or
  by a service manager sending `CTRL_BREAK_EVENT` to its process group,
  finishes the running task before exiting instead of being killed mid-task;
  Ctrl-C, which NSSM and WinSW send on stop, was already handled, and nothing
  on Windows delivers `SIGTERM`. `DEFAULT_SHUTDOWN_SIGNALS` is unchanged on
  other platforms, and a `GracefulShutdown` given its own `signals` is
  unaffected. The README's *Graceful Shutdown* section now says which ways
  of stopping a process on Windows reach the handler and which are a hard
  kill, *Deployment examples* gained NSSM and WinSW services with the stop
  timeout set longer than `--shutdown-timeout`, and *Running from a job
  scheduler* gained a Task Scheduler shape whose *Do not start a new
  instance* setting takes the place of `flock`. A new test starts a worker as
  a child process and stops it the way a supervisor would, on every
  platform. Existing projects need no changes.
  ([#31](https://github.com/tokibito/django-database-task/issues/31))
- **A monitoring API: status counts and queue age.** `get_queue_stats()`
  returns the counts per status (`pending_count`, `running_count`,
  `successful_count`, `failed_count`), the number of delayed tasks not yet
  due (`delayed_count`), and the time the oldest and newest pending task
  started waiting (`oldest_pending_waiting_since`,
  `newest_pending_waiting_since`), which is `max(enqueued_at, run_after)`, so
  a task scheduled for later does not read as queue age. `get_task_counts()`
  returns the counts per status alone. Both take `queue_name` and
  `backend_name`, are read in one aggregate query, and call the new
  `get_queue_stats()` and `get_status_counts()` methods of the backend, which
  a subclass can override. The keys are those of django-tasks-redis, so a
  collector written for one reads the other; `pending_count` keeps the
  meaning of `get_pending_task_count()`, leaving out the tasks counted in
  `delayed_count`. The README's new *Monitoring* section points at these for
  queue state and at the `task_finished` signal for task duration. Existing
  projects need no changes.
  ([#34](https://github.com/tokibito/django-database-task/issues/34))

- **Purging one task's results.** `purge_completed_database_tasks` takes
  `--task-path`, and `/tasks/purge/` takes `task_path` as a query parameter
  and as a JSON field, to delete only the results of the task with that path,
  matched exactly. A deployment that keeps results for a long time can clear
  a noisy task, such as a heartbeat enqueued every minute, early. It combines
  with `--days` and `--status`; without it every task path is purged, as
  before. Existing projects need no changes.
  ([#30](https://github.com/tokibito/django-database-task/issues/30))
- **Simplified Chinese, Brazilian Portuguese and Spanish translations.** The
  admin and the help of the management commands are now translated under a
  `zh-hans`, `pt-br` or `es` locale, as they already were under a Japanese
  one. The terms follow the django-tasks-redis catalogues, so the two
  packages read the same under each locale.
  ([#33](https://github.com/tokibito/django-database-task/issues/33))
- **Task path and priority filters in the admin.** The task list's sidebar
  now filters by task path and priority as well as by status, queue and
  backend, each listing the distinct values of the stored tasks. Existing
  projects need no changes.
  ([#29](https://github.com/tokibito/django-database-task/issues/29))
- **Purging from your own code.** `purge_completed_tasks()` deletes completed
  tasks as `purge_completed_database_tasks` does, for a project that purges
  from a periodic task or other code of its own instead of through the
  command or `/tasks/purge/`. It takes `backend_name`, `days`, `statuses`,
  `batch_size`, `dry_run` and `task_path`, and returns the number of tasks
  deleted. Its defaults are those of `purge_completed_tasks()` in
  django-tasks-redis rather than the command's: it purges the `default`
  backend's tasks only (`backend_name=None` for every backend) and keeps the
  last 7 days. It raises `ValueError` for a negative `days`, which would
  otherwise match every completed task, and for a status other than
  `SUCCESSFUL` and `FAILED`. The command and the endpoint are unchanged,
  including their default of `days=0`. Existing projects need no changes.
  ([#46](https://github.com/tokibito/django-database-task/issues/46))

### Changed

- **The signal-driven tests are skipped on Windows.** The tests that deliver
  a `SIGTERM` or `SIGINT` to the test process with `os.kill()` are skipped
  there, because on Windows `os.kill()` terminates the process instead of
  running the handler, and a whole-suite run used to look like a hang; the
  tests that only install the handlers now sit in their own classes and run
  everywhere. CI gained a Windows job that runs the suite on SQLite. Only
  the test suite and CI change; the package is unaffected.
  ([#27](https://github.com/tokibito/django-database-task/issues/27))
- **`GET /tasks/status/` returns the queue stats.** The response carries the
  keys of `get_queue_stats()` alongside `pending_count`, with the waiting
  times in ISO 8601 (`null` when no task is pending). `pending_count` is the
  same number as before, so a health check reading it is unaffected, and a
  backend that is not a database backend still returns `pending_count` alone.
  The endpoint's authentication is unchanged. Existing projects need no
  changes.
  ([#34](https://github.com/tokibito/django-database-task/issues/34))

### Removed

- `TaskBroker.enqueue()`, deprecated in 0.5 and removed here as announced. A
  broker that overrides it instead of `notify()` is no longer called: the
  backend calls `notify()`, which raises `NotImplementedError` on
  `TaskBroker`, and logs `Broker X failed to notify about task Y` at ERROR
  for every task, as for any broker failure. The task is saved as before, so
  `run_database_tasks` and the HTTP endpoints still pick it up, but the
  external service is no longer told about it. Code that called
  `broker.enqueue()` by hand gets an `AttributeError`; call `notify()`.
  Bundled brokers and the `BROKER` option are unaffected, as are brokers
  already on `notify()`; only a broker written by hand against 0.4 that was
  not renamed, which has warned since 0.5, needs the change.

### Fixed

- A task could run twice when more than one worker polled the same queue.
  `fetch_task()` took the row with `SELECT FOR UPDATE SKIP LOCKED` but
  released the lock on return, and `run_task()` then wrote `RUNNING` without
  checking the status, so a second worker that fetched the row in between ran
  the same task, and its worker id overwrote the first attempt's. `run_task()`
  now moves the row from `READY` to `RUNNING` inside a locked transaction that
  re-checks the status, appends the worker id to the list stored in the
  database, and returns `None` instead of running a task that is no longer
  `READY`. `process_one_task()` moves on to the next task in that case,
  `run_database_tasks` reports it without counting it, and the admin action
  counts it as skipped. Existing projects need no changes; a project calling
  `backend.run_task()` directly should expect `None` for a task another
  worker claimed first.
- A task whose function could not be imported (the module was renamed, the
  function removed, a worker running older code than the enqueuer) was left
  `RUNNING` with no error recorded. `run_task()` wrote `RUNNING` and then
  raised out of the import, before the block that records a failure, so
  nothing told the task apart from one held by a live worker until
  `requeue_stale_database_tasks` requeued it for the next worker to fail on
  in the same way, and a broker redelivered its message for as long as that
  went on. It is now recorded `FAILED` with the traceback in its errors and
  `finished_at` set, the same as a task that raised: the admin shows the
  error, *Retry failed tasks* runs it again once the code is fixed, and the
  broker message is acknowledged. The ERROR record `Task could not be
  started` reports it, with `status` and `error_class`, in place of the
  worker's `Worker could not run task`, which is now only logged when the
  worker itself fails (a database error during the claim, say). The
  `task_started` and `task_finished` signals are not sent for such a task,
  since there is no task object to send them with. Existing projects need
  no changes.
- An invalid `--empty-exit-code` or `--failed-exit-code` given to
  `run_database_tasks` on the command line (`abc`, `4.5`, `-1`, `300`)
  printed a `CommandError` traceback and exited 1. The option parser raised
  `CommandError`, which argparse does not turn into a usage error, and
  `run_from_argv()` parses the arguments outside the block that catches it.
  It now raises `argparse.ArgumentTypeError`, so the command prints its
  usage and a one-line error and exits 2, like any other invalid option.
  `call_command()` still raises `CommandError`. Valid values and the
  defaults are unchanged; existing projects need no changes.
  ([#22](https://github.com/tokibito/django-database-task/issues/22))
- Two records `run_database_tasks` writes on the broker path carried fewer
  fields than the README's *Structured logging* section promises, so they
  could not be filtered like the others. `Worker could not run task from
  broker` carried only `worker_id` and `task_id`; it now carries the full
  task set (`task_path`, `queue_name`, `priority` and `backend_alias` as
  well), read from the task's row, and keeps the two it had when the row
  cannot be read either. `Error receiving from broker` now carries
  `backend_alias` alongside `worker_id`, `queue_name` and `broker`. Both are
  listed in the README's record table. No field was renamed or removed and
  the messages are unchanged, so existing log filters keep matching;
  existing projects need no changes.
  ([#32](https://github.com/tokibito/django-database-task/issues/32))
- The admin's "ID", "Task" and "Status" column headers stayed in English
  under a Japanese locale, while the field names and action descriptions
  around them were translated. They are now marked for translation and in
  the Japanese catalogue. Existing projects need no changes.
  ([#28](https://github.com/tokibito/django-database-task/issues/28))
- The `--help` of `run_database_tasks`, `purge_completed_database_tasks` and
  `requeue_stale_database_tasks` was in English under any locale: neither the
  command descriptions nor the option help were marked for translation. They
  are now in the Japanese catalogue, and are translated when the parser is
  built rather than lazily, since argparse cannot format a lazy string. The
  English text, the options and their defaults are unchanged, and so is what
  the commands print while they run; existing projects need no changes.
  ([#28](https://github.com/tokibito/django-database-task/issues/28))
- `test_wait_blocks_until_timeout` could fail on Windows. Windows can measure
  a `threading.Event.wait()` slightly short of its timeout, so the test's
  `elapsed >= 0.1` could fail there, as it did in the first Windows CI run of
  django-tasks-redis. The lower bound is now 0.08, still below one Windows
  clock tick and still failing on an instant return; what the test checks is
  that `wait()` blocked, not the exact duration. Only the test suite changes;
  the package is unaffected.
  ([#27](https://github.com/tokibito/django-database-task/issues/27))
- The SQS integration tests failed at setup on Windows. They started moto on
  its default address, `0.0.0.0`, and connected to the address the server
  reported, which Windows refuses (`WinError 10049`). moto is now bound to
  `127.0.0.1`, which also keeps it off the network. Only the test suite
  changes; the package is unaffected.
  ([#52](https://github.com/tokibito/django-database-task/pull/52))

### Documentation

- The timer-driven systemd unit in the README lists 4 in `SuccessExitStatus`
  as the code for an idle run, but its `ExecStart` did not pass
  `--empty-exit-code=4`, so an idle run exited 0 and the 4 never occurred.
  The `ExecStart` line now passes it, matching the `flock` example above it.

## 0.5.0

### Added

- **Recovery of tasks left in `RUNNING`**
  (`manage.py requeue_stale_database_tasks --older-than 15m`). A worker killed
  outright — SIGKILL, the OOM killer, a node failure — never writes a result,
  so the task it held stays `RUNNING` and no other worker picks it up. The new
  command finds those tasks and puts them back in `READY`. Previously the only
  way out was a hand-written query.
- `--older-than` is required and takes a unit (`90s`, `15m`, `2h`, `1d`). It
  has to be longer than the longest task takes to run: nothing distinguishes a
  dead worker from a slow task, so a threshold below that requeues tasks that
  are still running.
- `--max-attempts` (default 3) marks a task `FAILED` instead of requeueing it
  once it has been handed to that many workers, so a task that kills its own
  worker cannot be requeued forever.
- `--mark-failed` records stale tasks as `FAILED` without requeueing them, for
  tasks that are not safe to run twice, and `--notify-broker` re-notifies the
  broker for workers that only receive from one. Also available as
  `django_database_task.requeue_stale_tasks()` and as a "Requeue tasks stuck in
  running" action in the Django admin.
- **PostgreSQL LISTEN/NOTIFY broker**
  (`django_database_task.postgres.PostgresNotifyDatabaseBackend`). Notifies a
  channel of the database the tasks are already stored in, so a waiting worker
  starts the task in milliseconds instead of on the next poll. It needs no
  queue, no credentials and no extra service — only the PostgreSQL connection
  the project already has.
- The notification is sent with `pg_notify()` on the connection that inserted
  the task and inside the same transaction, so PostgreSQL delivers it on
  commit. A worker is never told about a task it cannot yet see, or one whose
  transaction was rolled back.
- A `postgres` extra, for a project that has not installed a PostgreSQL driver
  yet. psycopg 3 and psycopg2 both work.
- **Exit codes for job schedulers**: `run_database_tasks --empty-exit-code` and
  `--failed-exit-code`. An on-premise scheduler (JP1, Hinemos, Rundeck, cron, a
  systemd timer) decides what happened from the exit code, and the command
  previously exited 0 whether it drained the queue, found nothing, or ran a
  task that failed. Both options default to 0, so nothing changes for an
  existing `cron` line or Kubernetes `Job` until they are set. A failed task
  outranks an idle run; a broker that could not be reached is neither.
- **Structured log fields.** The library's log records now carry their context
  as attributes — `task_id`, `task_path`, `queue_name`, `priority`,
  `backend_alias`, `worker_id`, plus `status`, `duration_ms` and `error_class`
  where they apply — instead of only interpolating it into the message. A JSON
  formatter now emits fields an operator can filter on. `Task started`,
  `Worker started` and `Worker finished` records are new; the last carries
  `tasks_processed`, `tasks_failed` and `exit_code`.
- Documentation for running the worker from a job scheduler: the exit code
  table, `flock` for keeping a slow run from being overlapped by the next one,
  systemd unit samples for both the timer-driven and the long-running shape,
  and a `LOGGING` configuration that produces JSON.

### Changed

- A broker's `enqueue()` method is now called `notify()`. The old name read as
  if it enqueued the task, which is the backend's job: a broker is only told
  about a task the database already holds, and carries nothing but its id. The
  new name matches what the method does, what `notify_broker()` is called and
  what every broker docstring already said.
- The log record for a broker failure now reads `Broker X failed to notify
  about task Y`, in place of `failed to enqueue task`.

### Deprecated

- `TaskBroker.enqueue()`. A broker that overrides it is still called, with a
  `DeprecationWarning`, and stops being called in 0.6. Rename it to `notify()`.
  Bundled brokers and the `BROKER` option are unaffected; only a broker written
  by hand against 0.4 needs the change.

### Removed

- `get_auth_handler()` (singular), deprecated in 0.4 and removed here as
  announced. A backend that overrides it is no longer called and its endpoints
  fall back to whatever `get_auth_handlers()` returns — which, unless the
  backend also overrides that or sets `AUTH_HANDLERS`, is nothing, leaving the
  endpoints unauthenticated. Override `get_auth_handlers()` instead. The
  `CLOUD_TASKS_*` options, `AUTH_HANDLERS` and the bundled backends are
  unaffected.

## 0.4.0

Brokers — the services that trigger execution of a saved task — are now
separate from the task backend, and Amazon SQS joins Cloud Tasks as one of
them.

**Existing projects need no changes.** The settings, the URLs, the management
commands and their defaults all behave as they did in 0.3.

### Added

- **Amazon SQS broker** (`django_database_task.sqs.SQSDatabaseBackend`,
  `pip install django-database-task[sqs]`). Sends a message naming the task,
  and `run_database_tasks` receives it. A task deferred beyond the 15 minute
  SQS delay limit stays in the database for the worker's database sweep.
- **`--source` for `run_database_tasks`**: `auto` (default), `db`, `broker` or
  `both`. `auto` means `both` when the backend has a broker a worker can
  receive from, and `db` otherwise, so the command is run the same way as
  before either way. `--wait-time` and `--max-messages` go with it.
- **The broker abstraction** (`django_database_task.brokers`): `TaskBroker`,
  `HTTPPushBroker` and `PullBroker`. A project attaches its own with the
  `BROKER` option.
- **Several authentication handlers per backend**, through
  `get_auth_handlers()`. A request is accepted as soon as one handler accepts
  it, so the service that calls the endpoints and an external cron job can use
  different credentials. Configure them with the `AUTH_HANDLERS` option, and
  limit one to some endpoints with `ENDPOINTS`.
- **Bundled authentication handlers** in `django_database_task.auth`:
  `SharedSecretAuth`, `HMACAuth` and `StaffOnlyAuth`, with `build_signature()`
  for callers that have to sign a request for `HMACAuth`.
- **AWS environment detection** in `django_database_task.sqs`:
  `detect_aws_region()`, `is_lambda()` and `is_ecs()`, alongside the existing
  Cloud Tasks ones.
- The brokers themselves are importable, for a project that wants one on a
  backend of its own: `django_database_task.sqs.SQSBroker` and
  `django_database_task.cloudtasks.CloudTasksBroker`.

### Fixed

- Enabling Cloud Tasks OIDC no longer locks every other caller out of the task
  endpoints. Since 0.3.1 the OIDC handler was applied to all of them, so an
  external cron job calling `/tasks/run/` or `/tasks/purge/` was rejected.
- The Cloud Tasks tests were skipped on every run, in CI included, because the
  `cloudtasks` extra was never installed. Four of them had gone stale
  unnoticed.

### Deprecated

- `get_auth_handler()` (singular). It still works, with a
  `DeprecationWarning`, and is removed in 0.5. Override `get_auth_handlers()`
  instead.

### Documentation

- A *Task Brokers* section in the README, and an Amazon SQS one with a
  sequence diagram beside the ones the database backend and Cloud Tasks
  already had.
- An SQS walkthrough in `examples/`, run against a local mock: set
  `DEMO_BROKER=sqs` to point the demo project at it.
- `CONTRIBUTING.md`, covering the development setup, the tests, and how to add
  a broker.
- This file. Releases before 0.4.0 are in the git history and the GitHub
  releases.
