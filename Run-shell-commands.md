`runez` original purpose (the name was trying to sound like "run ez" or "run easy") was to introduce a way to invoke shell commands without having to repeat too much code.

All I/O calls (including `runez.run()`) accept the same named arguments, with the same convention:
- `fatal=` can override whether the call is considered fatal or not ("fatal" implies an exception is raised on failure)
- `dryrun=` can override the globally tracked `--dryrun` mode (I/O calls in dryrun mode just print `Would ...` instead of actually doing the thing)
- `logger=` can override the globally configured default logger (`runez.log.spec.default_logger`)

You can use function `runez.run()` allows to accomplish this. Let's consider the simple example of just capturing the output of `ls -l .`:

Example:

```python
import runez

r = runez.run("ls", "-l", ".")
print(r.succeeded)
print(r.output)
```

By default, this simple invocation will:
- Raise `runez.system.AbortException` (with a descriptive error message) if the invocation fails (ie: `ls` exits with code != 0)
- Respect current `--dryrun` mode (will print `Would run: ls -l .` instead of actually running it if we're in dryrun mode)
- Log a debug-level message stating `Running: ls -l .`

All of these defaults can be overridden per call, for example:
- `runez.run("ls", ".", dryrun=False)` will make the call NOT be in dryrun mode (even if `runez.DRYRUN` is currently True)
- `runez.run("ls", ".", fatal=False)` will make it so that the call is NOT fatal (inspect returned object to check whether call failed or not)
- `runez.run("ls", ".", logger=None)` will disable any log chatter from the call