# IcalPythonExecution

Schedule Python code with an ordinary calendar.
Put a script in a calendar event's description, and this program runs it when the event starts and when it ends.

Any calendar app that can publish an iCalendar (`.ics`) feed, such as Google Calendar, becomes the schedule editor.
Recurring events, moved meetings and one-off exceptions are all handled by the calendar, so there is no cron syntax to learn and the schedule can be changed from a phone.
Because the calendar is shared over the internet, each script can be signed, and an unsigned or changed script is refused instead of run.

![A terminal running main.py: it waits for each event, prints the output of its onStart() and onEnd(), and refuses one event with an invalid signature](docs/images/run.png)

The image above is a real run against a small test calendar, with signing on.
`Lights` and `CO2` overlap, `Feed` repeats, and the event whose script was changed after it was signed is refused with an invalid signature instead of run.

This is a small prototype (about 175 lines, written in April 2025).
The same idea later became [AquariumIcal](https://github.com/HGinnerup/AquariumIcal), where an ESP32 reads a Google calendar to switch relays, LED colours and a feeding motor.

## How it works

1. `src/main.py` downloads the `.ics` file once at start-up.
2. [`recurring-ical-events`](https://pypi.org/project/recurring-ical-events/) expands it into the upcoming occurrences, including every repetition of recurring events.
3. For each occurrence, in order, the program waits until it starts, checks the signature and loads the description as Python code.
4. Each event then runs in its own `asyncio` task: `onStart()` is called at the start time and `onEnd()` at the end time, so overlapping events do not block each other.

The code lives in `ExecutableCalendarEvent` (`src/calendar_helpers/ExecutableCalendarEvent.py`), which wraps one calendar occurrence.

## Writing an event

The description of an event is the script.
It may define `onStart()`, `onEnd()` or both:

```python
def onStart():
    print("Lights on")

def onEnd():
    print("Lights off")
```

With signing turned on, the first line of the description is the signature and the code follows on the next line:

```text
3f0c…e91a
def onStart():
    print("Lights on")
```

The signature is the SHA-256 hex digest of the code followed by your key.
This snippet prints it for a script in `script.py`:

```python
import hashlib

key = "your-secret-key"
code = open("script.py").read()
print(hashlib.sha256((code + key).encode()).hexdigest())
```

Paste the signature, a newline and then the exact same code into the event description.

## Running it

You need Python 3 and an iCalendar URL; for Google Calendar, that is the calendar's secret address in iCal format.

```sh
pip install -r requirements.txt
```

Set the two values at the top of `src/main.py`:

- `ical_url`: the URL of the `.ics` feed (a `file:///…` URL works for a local file).
- `hash_key`: your signing key, or `None` to run scripts without a signature check.

Then run it from `src/`:

```sh
cd src
python main.py
```

It prints each upcoming event, how long it waits, and when each `onStart` and `onEnd` runs.

## Limits

It is a working first draft, not a finished tool:

- Anyone who can edit the calendar can run code on the machine unless signing is on; keep `hash_key` set and secret.
- The signature is a plain SHA-256 of code and key, not an HMAC, and a rejected script's log line prints the signature that would have been accepted.
- The calendar is read once at start-up; restart the program to pick up changes.
- The program stops when it has started the last event it found, so that event's `onEnd()` may never run.
- It compares event times with the local clock without a time zone, so on a machine set to a zone ahead of UTC, events starting within that offset can be skipped; running with `TZ=UTC` avoids it.
- All-day events are not supported: an all-day event stops the program with a `TypeError`.
- Settings are variables in `main.py`; there is no command line or config file.

## What it shows

- Using a standard format (iCalendar, RFC 5545) and an existing library for recurrence instead of reinventing a scheduler.
- Concurrent waiting with `asyncio`, so many events can be pending at once.
- Treating remote input as untrusted: code from a shared calendar is checked against a key before it runs.

## License

MIT, see [LICENSE](LICENSE).
