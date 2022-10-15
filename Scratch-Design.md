### Problem Statement

ClojureScript programs often need to consume JavaScript APIs,
e.g. Node's APIs when writing Node scripts or libraries
or the VS-Code API when writing extensions.

Currently there is little editor support, as Clojure tools such as
Clojure-LSP know nothing about the JavaScript APIs.

Some interop pain can be lessened with libraries such as
[cljs-bean](https://github.com/mfikes/cljs-bean)
or [js-interop](https://github.com/applied-science/js-interop),
but still they don't provide any help with finding out how to
use an API.

However, almost every JavaScript API out there provides
TypeScript type information in form of `.d.ts` files.

Dots aims to make use of this information source to provide API
support for ClojureScript programmers.

## Solution

We could integrate with tools such as Calva or Clojure-LSP
to look for TypeScript declarations for required JavaScript modules,
and provide features like completion, jump to definition, etc.

We might also be able write our own Language Server that augments
Clojure-LSP and provides the missing pieces.

However, this would still require programmers to take care of
JavaScript interop for every call, and limit Dots' use to users of
these tools.

Alternatively, we build Dots as a code generator for ClojureScript code
that wraps the JavaScript API and provides docstrings and type hints
from TypeScript.  As this is plain old ClojureScript, it should work in
all existing tooling, including API doc generators.

## How to parse TypeScript

* Write our own parser
* Use some third-party grammar such as the one for
  [ANTLR](https://github.com/antlr/grammars-v4/tree/master/javascript/typescript)
* Use the TypeScript compiler directly
  * Using the Compiler API from ClojureScript
  * Using the Language Service API  from ClojureScript
  * Using the TypeScript server

We could also create a thin abstraction layer that uses the TypeScript server
for Clojure and the API directly for ClojureScript.

## General operation mode

* Set up a node environment, e.g. by installing `@types` modules for the
  API we want to process.
* Create a TypeScript _program_ (or just the _Compiler Host_),
  optionally configuring or hooking in options and resolution strategies.
  * This is a fake program as we don't plan on providing our own
    typescript sources, but we want to use it to resolve modules.
  * We might support `tsconfig.json` here.
  * We could provide config and/or options from Clojure via `clj->js`,
    as they should be JSON-serializable and thus don't contain
    exotic types?
* Ask the host to resolve the module we are interested in
* Walk the AST and track exported symbols (see below)
* [Use the TypeChecker](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API#using-the-type-checker)
  to obtain polished information about symbols
* Create a Clojure representation of the artifacts to create for this symbol
* Emit ClojureScript namespaces and vars from the internal representation