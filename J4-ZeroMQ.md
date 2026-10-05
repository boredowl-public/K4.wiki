J4 supports ZeroMQ (0MQ) publishing through an explicitly installed **publisher class**, backed by the pure-Java **JeroMQ 0.6.0** implementation. External subscribers, including Python programs using PyZMQ, can receive these messages over TCP.

[ J4 language reference ](J4-Language-Reference) | [ J4 word index ](J4-Index-of-words)

## Word summary

| Word or syntax | Stack effect | Purpose |
|---|---|---|
| `vocab ZMQ` | `( -- )` | Create an empty vocabulary. Repeating it is an error. |
| `setvocab ZMQ` | `( -- )` | Select the existing vocabulary. |
| `install publisher` | `( -- )` | Install the publisher class in the current vocabulary. |
| `publisher name` | `( endpoint -- )` | Bind a named PUB socket to the endpoint string. |
| `name.send` | `( topic value -- )` | Publish a string topic and printable value. |
| `name.close` | `( -- )` | Close the publisher. |
| `name.reopen` | `( -- )` | Rebind the publisher to its original endpoint. |

## vocab and setvocab

`vocab name` and `setvocab name` are general-purpose vocabulary words. `vocab ZMQ` creates an empty vocabulary; the name ZMQ has no special behaviour. `setvocab ZMQ` selects it. Repeating vocabulary creation is an error. `vocab` is an interpreter declaration; `setvocab` can also be compiled into a word, and `!vocab` selects a vocabulary using a string from the stack.

## install

**Syntax:** `install publisher`. **Stack:** `( -- )`.

Explicitly installs the publisher class in the current vocabulary. This is an interpreter-only declaration. Unknown installer names and an existing local word named `publisher` are errors. Installation does not open a socket; creating a publisher instance does.

You can use any vocabulary name, or install directly into the root vocabulary `_`. Creating or selecting a vocabulary never installs publisher automatically. In a fresh interpreter, `install publisher` alone is sufficient before creating a publisher instance. Existing scripts that relied on `vocab ZMQ` to load publisher must add `install publisher` after selecting the intended vocabulary.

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
vocab ZMQ
setvocab ZMQ
install publisher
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
