# Welcome to the J4 Wiki

[J4 structs: packed payloads, methods and automatic reception](J4-Structs).

J4 is used with the KAT desktop application to automate processes in KAT. It can be used to create dashboards, and remotely control objects in an attached K4net network of EDDIE hardware modules or third party hardware.

J4 is the desktop complement to K4 that is used as the operating system control language for EDDIE hardware that uses the K4/RT operating system. You use the KAT application terminal to communicate with this hardware and execute K4 words remotely. KAT also allows you to embed the words that you develop in flash on the EDDIE device by editing and downloading blocks of code.

The technical reference for K4 can be found [here](https://github.com/boredowl-public/K4/wiki).

## Concepts

- [Variables, constants and parameters](https://github.com/boredowl-public/K4/wiki/Variables-and-Constants)
- [Objects, classes and instances](https://github.com/boredowl-public/K4/wiki/J4-Objects)

- [Members through stack references: `$.<selector>`](https://github.com/boredowl-public/K4/wiki/J4-Objects#members-through-stack-references)

## KAT Dashboards and Widgets

A dashboard is a customisable window in the KAT application. When KAT is used as a development environment, these windows are viewable components of the entire application. For deployment of user facing systems, KAT can be run in "kiosk" mode that only displays the dashboard window. It is also possible to use KAT in "headless" mode where it has no visible components, but runs as a communications gateway between EDDIE hardware and wider communications networks. In all three modes, J4 plays a role in customizing KAT's behaviour to suit your application.

The [J4 dashboard control words and widget types](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) are documented separately. Canvas drawing, including static objects and sprites, is described on the [CANVAS widget page](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS).

## ZeroMQ publishing

See [J4 ZeroMQ](J4-ZeroMQ) for direct instantiation of the built-in `publisher` class, multiple independent publishers, `.send`, `.close` and `.reopen`, including stack effects, delivery limits, a J4 publisher example and a matching Python subscriber.
