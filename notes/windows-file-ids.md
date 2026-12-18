# A Windows volume serial that SQLite could not store

*December 2026, from work on [LogPulse Sentinel](https://github.com/artyom129/logpulse-sentinel)*

LogPulse tails log files and remembers where it stopped, so a restart picks up at the next unread line instead of reading the whole file again. For each file it stores three numbers in SQLite: the device, the inode and the byte offset. If the device and inode still match on the next start, the file is the same one and reading resumes at the offset. If they changed, the file was rotated and reading starts from the top.

The tests passed in CI on Linux and on my Windows machine. Then I ran the demo from the project folder on drive D: and the header of the dashboard said:

```text
Can't read application.log. Check the file and its permissions.
```

The file was fine. The log of the service had the real reason:

```text
File "app/database.py", line 728, in save_offset
    conn.execute(
OverflowError: Python int too large to convert to SQLite INTEGER
```

## What was going on

On Windows, `os.stat()` fills `st_dev` with the volume serial number and `st_ino` with the file id. On that disk:

```python
>>> s = os.stat("sample_logs/application.log")
>>> s.st_dev
14166225106087091604
```

That is larger than 2^63. SQLite integers are signed 64-bit, so the largest value it can store is 2^63 − 1, and Python's `sqlite3` refuses anything bigger. Since Python 3.12, `st_ino` on Windows can also be wider than 64 bits on ReFS volumes.

The read itself worked, and the new lines were recorded as incidents. Saving the offset afterwards failed, and the monitor reported the whole scan as a failure. While the service ran, it kept its place in memory, so nothing looked wrong apart from the message. After a restart there was no saved position, the file was read from the beginning again, and every old line was counted a second time.

On the same machine, drive C: has the serial 7664186424767855209, just under 2^63. The tests write their files to a temp folder on C:, so they never saw the problem. On Linux `st_dev` is small, so CI never saw it either.

## The fix

The monitor only ever compares these numbers for equality. It never does arithmetic on them. So they are folded into the signed 64-bit range before they are stored:

```python
def _sqlite_int(value: int) -> int:
    value = int(value) & 0xFFFFFFFFFFFFFFFF
    return value - (1 << 64) if value >= 1 << 63 else value
```

For any value that fits in 64 bits this is one-to-one, so two different files never get the same identity. A 128-bit ReFS file id keeps its low 64 bits. In theory two files could then collide, but the device number has to match as well, and the worst result is one file read from the start again.

## The test

The test does not need a Windows disk. It replaces `Path.stat` with one that reports a large `st_dev` and `st_ino`, runs a scan, checks there is no error, appends a line and checks that a fresh monitor reads only that new line:

```python
monkeypatch.setattr(type(log_file), "stat", lambda self, **kw: BigStat(real_stat(self, **kw)))
monitor = LogMonitor(IncidentEngine(settings))
assert monitor.tick() == 1
assert monitor.status.last_error is None
```

Without the fix the first scan already fails: it reports 0 lines and an error, the same thing the dashboard showed.

## What I took from it

- A value read from the operating system has the range the operating system gives it, not the range that happens to show up in CI. Identifiers from `stat` should be treated as opaque.
- "Can't read the file" was the wrong message for a failure that happened after the read. The status should say which step failed.
- Running the service from a second disk found what 100 tests in one temp folder did not.
