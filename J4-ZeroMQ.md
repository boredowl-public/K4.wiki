J4 supports ZeroMQ (0MQ) publishing through the built-in **publisher class**, backed by the pure-Java **JeroMQ 0.6.0** implementation. External subscribers, including Python programs using PyZMQ, can receive these messages over TCP.

[ J4 language reference ](J4-Language-Reference) | [ J4 word index ](J4-Index-of-words)

## Word summary

| Word or syntax | Stack effect | Purpose |
|---|---|---|
| `publisher name` | `( endpoint -- )` | Bind a named PUB socket to the endpoint string. |
| `name.send` | `( topic value -- )` | Publish a string topic and printable value. |
| `name.close` | `( -- )` | Close the publisher. |
| `name.reopen` | `( -- )` | Rebind the publisher to its original endpoint. |

## Built-in class and optional vocabularies

`publisher` is available when J4 starts. Instantiate it directly with `endpoint publisher name`; no installation command or special vocabulary is required. Each instance owns an independent socket. Registering the built-in class does not open a socket; instantiating it does.

Vocabularies are optional for organising instance names. For example, `vocab Telemetry setvocab Telemetry` selects a new empty vocabulary before creating an instance. The built-in publisher class remains available through root lookup. All new vocabularies, including one named `ZMQ`, are empty and have no automatic provider loading. `vocab` is an interpreter declaration; `setvocab` can also be compiled, and `!vocab` selects using a stack string.

## publisher

**Syntax:** `endpoint publisher name`. **Stack:** `( endpoint -- )`.

The endpoint must be a string. The declaration creates a named publisher instance and **binds** a PUB socket; subscribers connect to it. The name must be unused in the current vocabulary and must not contain a dot. An invalid endpoint or an endpoint already in use reports a bind error. Instance creation is an interpreter declaration, not a compiled operation.

## .send

**Syntax:** `name.send`. **Stack:** `( topic value -- )`.

The topic must be a string. Each publication consists of exactly two UTF-8 message frames: the topic followed by the value's normal J4 printable representation. For example, a numeric value of `23.5` is transmitted as text `23.5`, not binary floating point or JSON. Subscribers can filter by topic prefix. Sending while closed reports an error. Methods can be called from compiled words.

## .close

**Syntax:** `name.close`. **Stack:** `( -- )`.

Releases the socket. Repeating close is harmless while the interpreter is active. Close uses zero linger, so queued messages may be discarded.

## .reopen

**Syntax:** `name.reopen`. **Stack:** `( -- )`.

Closes any existing socket and binds a new PUB socket to the original endpoint, even when already open. A failed rebind leaves the publisher closed so the operation can be retried. Reopening after interpreter shutdown is not permitted.

## J4 publisher example

Create the publisher in J4:

~~~forth
." tcp://*:5555" publisher updates
~~~

Start the Python subscriber below and allow a moment for the connection and subscription to become established. Then execute:

~~~forth
." temperature" 23.5 updates.send
." status" ." ready" updates.send

: report ." temperature" 24.1 updates.send ;
report
~~~

Close and restart the publisher when needed:

~~~forth
updates.close
updates.reopen
~~~

After reopening, allow subscriptions to reconnect before sending again.

## Multiple independent publishers

Create another instance with a distinct bind endpoint:

~~~forth
." tcp://*:5556" publisher events
." status" ." ready" events.send
~~~

`updates` and `events` coexist. Each has its own `.send`, `.close` and `.reopen` methods. Closing or reopening `updates` does not close or restart `events`. A subscriber for `events` connects to port 5556. Interpreter shutdown closes all instances.

## Python subscriber example

Install PyZMQ:

~~~sh
python3 -m pip install pyzmq
~~~

Save as `subscriber.py`:

~~~python
import zmq

context = zmq.Context()
subscriber = context.socket(zmq.SUB)
subscriber.setsockopt(zmq.LINGER, 0)
subscriber.setsockopt_string(zmq.SUBSCRIBE, "")  # Receive all topics.
subscriber.connect("tcp://localhost:5555")

print("Listening on port 5555. Press Ctrl+C to stop.", flush=True)

try:
    while True:
        topic, value = subscriber.recv_multipart()
        print(f"{topic.decode('utf-8')}: {value.decode('utf-8')}", flush=True)
except KeyboardInterrupt:
    pass
finally:
    subscriber.close()
    context.term()
~~~

Run:

~~~sh
python3 subscriber.py
~~~

Expected output from the three sends above:

~~~text
temperature: 23.5
status: ready
temperature: 24.1
~~~

For J4 on another computer, replace `localhost` with its hostname or IP address. To receive only topics beginning with `temperature`, replace the empty subscription string with `"temperature"`. The subscriber expects J4's two-frame message format and displays values as text.

## Support and delivery limits

- J4 exposes PUB publishing only: there are no J4 subscriber/receive words, REQ/REP or PUSH/PULL words, or general socket-configuration words in this interface.
- Endpoint strings use standard ZeroMQ syntax. **Use TCP for native ZeroMQ/PyZMQ interoperability.** JeroMQ's `ipc://` transport uses loopback TCP internally and does not interoperate with native libzmq Unix-domain IPC.
- PUB delivery is asynchronous and best effort. Messages sent before subscriptions arrive, or to slow subscribers, may be dropped. Successful sending does not acknowledge receipt; old messages are not replayed to a new subscriber.
- Socket operations run on one dedicated worker thread per shared J4 dictionary so signal handlers and interactive commands can share publishers.
- Closing the J4 REPL or standalone shell, or calling Java `J4.close()`, closes the shared interpreter's publishers. A shutdown hook handles normal JVM exit.

The word behaviour was checked against J4's `ZmqWords.java` and `J4Zmq.java` implementation. The Python example illustrates the matching wire format; it was not executed against a live J4 publisher during preparation of this page.
