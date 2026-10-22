# exit

In a forked task, end that task and release its context; other tasks and the REPL continue. This does not invoke the TERM handler. See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks).

At the REPL, request that the current K4 environment end. The core word sets K4's ended flag; the surrounding platform determines how that request is completed.

### Stack Notation

`( -- )`

`exit` does not return to the following K4 word under normal platform handling.

### Example

```k4
." finished" .s
exit
```

On desktop environments, `exit` normally stops the K4 command loop and terminates the K4 process. On most embedded environments, the host runtime responds by resetting the system. For example, the shared EDDIE embedded runtime calls the processor's system-reset operation after observing the ended flag.

The final behavior is platform-defined and may include target-specific shutdown, flushing, reset, or supervisory actions. Consult the documentation for the individual K4 system before relying on a particular effect.

### See also

[`state`](https://github.com/boredowl-public/K4/wiki/Word---state), [`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort), [`quit`](https://github.com/boredowl-public/K4/wiki/Word---quit)
