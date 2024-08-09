# The Remix Platform

[Remix devs: the internal wiki is [here](https://github.com/remixlabs/docs-internal/wiki).]

This wiki is being migrated to a public Notion site: https://curious-turnover-84b.notion.site/Remix-Platform-User-Guide-3e247ff418a94194a8376371117c6bb2.

Welcome to the Remix Labs central docs hub!

This wiki is intended as a gathering place for public-facing documentation of the Remix platform for early users. It is very much a work-in-progress, as the platform evolves and documentation is added. Please reach out to the Remix team if there is something you can't find.

For another high-level overview, see the [intro blog post](https://remixlabs.com/blog/intro.html).

## Overview

Remix is a platform for _composing_ and _sharing_ software, and _running_ it wherever you want. We target web and mobile-web pages; native mobile and desktop apps; iOS/MacOS widgets, shortcuts, and app clips; and headless server functions like webhook handlers for Slack, voice assistants, etc. App composing can be done in a desktop or cloud-backed web app; the cloud version can be run as a single self-hosted Docker container.

At a high level, the basic flow of app design and use in the platform is:

1. Apps are created or composed in the _builder_, which provides a visual environment for editing a set of underlying app definition data structures (essentially a node graph with nodes representing computation, visual output, and hooks for input/output actions, etc.).

2. The builder generates, from these data structures, _code_ in the custom [Mix language](The-Mix-Language).

3. The Mix code is _compiled_ into a custom bytecode ("QCode"). The builder's data structures, Mix code, and the compiled bytecode are all stored in the platform's database, but only the bytecode represents the "program" that will be run.

4. A Remix program can then run in one of our several runtime environments, each of which provides a _VM_ that executes the bytecode and provides low-level builtin functions and a _runtime_ that manages VM sessions and provides higher-level FFIs.

The various components of this stack are in many cases implemented in more than one way, and can be packaged into a variety of deployable Remix products.

## Building

Apps, flows, widgets -- it all starts in the _builder_. The builder currently exists as a web app backed by a cloud database and compiler service, with multiple app runtimes split between client and server. The whole thing can be packaged into a Docker image to self-host or run locally. The standalone desktop currently does not include the builder, but may eventually.

## Running

Remix apps can run in a variety of runtimes: a native iOS/Android container app, a cloud web runtime, a native Tauri-based desktop app for Mac/Windows/Linux, as well as many more specialized runtimes: iOS/MacOS widgets and shortcuts, iOS app clips, and server-based webhooks.

## Patching

Remix apps are modifiable at runtime via shareable patches, so end users can configure and remix their own UI adjustments and extensions.

## Sharing

Remix apps, patches, and app data are all easily shareable between users and devices via `.remix` files.


