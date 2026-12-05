

  # The original 0k repo by abndnce can be found here: https://github.com/abndnce/0k
- Made by Claude, with
  code stability checks and tests performed by myself
- credit to https://github.com/nautilus-os/GUST for ideas, check it out its pretty cool
- credit to https://github.com/MercuryWorkshop/scramjet for the underlying engine
# 0k HTML

**A Heavily Modified version of 0k, designed operate directly from `file://`.**

## Overview

0k HTML is an experimental browser-based proxy runtime that aims to reproduce the functionality of conventional service-worker-based proxies without requiring an HTTP server or actual service-worker registration.

Browsers impose significant restrictions on documents opened through `file://`, including opaque origins, unavailable service-worker functionality, restricted networking, and differences in URL resolution.

0k addresses these limitations through a custom JavaScript interception and rewriting architecture.

## Architecture

0k consists of several cooperating components:

1. **HTML Preprocessing (VSW):** Processes documents before browser parsing, rewriting URLs and deferring resource attributes to prevent premature native requests.
2. **JavaScript Rewriting:** Applies Scramjet-style transformations to website code, handling navigation, networking, module imports, and other browser operations.
3. **Runtime Shim:** Intercepts dynamically created elements, resource attributes, CSS modifications, and browser APIs that cannot be handled during initial preprocessing.
4. **Virtual Service Worker:** Provides a custom request-handling layer that coordinates URL resolution, request processing, and response delivery.
5. **Parent Networking Controller:** Handles actual network transport and communicates responses back to the virtual environment.
6. **Blob-Based Delivery:** Uses browser-managed object URLs to deliver retrieved resources without relying on native requests to their original URLs.

## Resource Interception

A major challenge with `file://` is preventing the browser from bypassing the proxy through native resource loading.

0k uses a two-stage interception approach:

- **Preprocessing:** Original resource URLs are preserved in internal `data-zk-*` attributes while native resource attributes are replaced with placeholders.
- **Runtime restoration:** The shim processes deferred resources and routes them through the proxy's loading mechanisms.

Resource handling includes:

- Images and responsive images (`src`, `srcset`)
- Audio and video
- Iframes and frames
- Stylesheets and CSS imports
- Fonts and CSS resource URLs
- Scripts and module imports
- Resource hints and preload directives
- Dynamically created DOM elements

CSSOM operations, including `insertRule()`, `replace()`, `replaceSync()`, and `setProperty()`, also require interception to handle dynamically modified stylesheets.

## Networking

Preserves the original system from 0k, including the pulsar relay. https://github.com/abndnce/pulsar

## Why `file://`?

`file://` URLs work offline across most environments without requiring web hosting or relying on external links that can break. Users simply open the local file directly.

## Development Goals
Improve general site compatibility by bypassing CORS and other things blocked by chrome - In progress
Achieve compatibility with unity games - Partly implemented, further implementation impossible due to chrome restrictions
Video playback - Working
Service Worker system - working (unreleased)


## Project Status
Actively developed, tested, optimized, and  patched for further compatibility. 
