Welcome to the Nano-Cluster FAQ!

# General FAQ

## Q: What does a "nano service" mean?

* Function-As-A-Service
* units are even smaller than micro-service

# Developer Experience FAQ

## Q: What is the benefit to the developer?

* You write and deliver your nano service by just writing a function
* a request is just a function call (not a sandbox env or launch of special managed infra)
* multiple requests can be handled from the same single-thread single-process
* transpose agnostic, this exact function can be called via HTTP request or via socket.io or websocket or rabbitmq or ...etc
* interoperability: for example, you can call python's SQLAlchemy from PHP.

## What are the supported languages?

* we far we support:
** python3 asyncio
** nodejs
** php fibers
** golang

## Are you going to add language X?

* all we need is a way to read standard input, call functions/methods at run time, suspend them until a response is received, then resume the suspended method
* we will consider it if it supports handling multiple requests from the same thread/process or if there is a huge value from supporting it
* if its async support is just masquerading thread pool it will not be considered.


# Sec-Ops FAQ

## Q: What is the security benefit of the Security StdIO Interface?

* The stack uses Standard I/O pipes, there is no way to sniff the traffic between the units.

# Dev-Ops FAQ

## Q: What is the operational benefit of this?

* simplicity
* observability: with no monkey patching or complex tools, bottle-necks are identified out of the box.
* no network overhead
* no network saturation due to inter-container communications

