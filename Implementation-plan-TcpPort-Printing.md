Below is a much more detailed, non‑redundant, implementation‑grade guide for an AI agent to build a TCP/IP stream driver, connect it to the spooler, and (optionally) add UI. Everything is based on static inspection and prior analysis; no code was executed.
TCP/IP Stream Driver + Spooler + UI: Exact Implementation Guide

Goal: A custom stream driver that sends printer data to a TCP/IP host/port, connects via PPT_CUSTOM, and optionally adds a TCP/IP options dialog in the printer UI.

0) Ground rules & constraints (must follow)

    No spooler core change required for the first working version.

    Use existing stream driver pattern (Netstr as a template).

    Use Library/Socket API (not socket drivers directly).

    INI‑only configuration is sufficient initially (customPortData or explicit keys).

    Follow GEOS style:

        ASM: tabs aligned to local code.

        GOC/C: 4 spaces, C89, variables at top.

        _pascal by default.

        Small buffers (≤8 KB preferred).

        No globals in libraries; use per‑instance context.

1) Architecture overview (exact data flow)

Printer setup (INI)
    ↓
Spooler UI (Custom port selected)
    - Loads customPortData into CPP_info
    ↓
Spooler process (processCustom.asm)
    - Loads custom stream driver geode
    - Calls STREAM_ESC_LOAD_OPTIONS (passes CPP_info)
    - Opens stream
    ↓
Your TCP/IP stream driver
    - Parses config
    - Opens TCP socket
    - Sends data on DR_STREAM_WRITE
    - Closes socket on DR_STREAM_CLOSE

Files involved:

    Include/Internal/spoolInt.def → defines PPT_CUSTOM + 128‑byte CPP_info

    Library/Spool/UI/uiPrintControl.asm → reads customPortData

    Library/Spool/Process/processCustom.asm → loads custom stream driver + calls escape

    Driver/Stream/Netstr/netstrMain.asm → good template

    Library/Socket/* → socket API

2) Spooler integration: exactly what is already provided
-   Port type wiring

    PPT_CUSTOM is already defined (Include/Internal/spoolInt.def).

    processCustom.asm loads the custom driver geode and calls STREAM_ESC_LOAD_OPTIONS, then DR_STREAM_OPEN.

-   Configuration input

    uiPrintControl.asm → PrinterGetCustomPortData

    Reads customPortData key from printer’s INI category and copies to CPP_info (128 bytes).

    This data is opaque to spooler: your driver interprets it.

Conclusion: You don’t need to change spooler to “connect” a TCP/IP driver. Just implement the custom stream driver and point to it in the printer’s config.

3) Build a new TCP/IP stream driver (core work)

3.1 Create driver directory + .gp

Location: Driver/Stream/TcpPort/

Create new .gp (clone Netstr’s structure):

    Use Driver/Stream/Netstr/netstr.gp as baseline.

    Ensure DriverType = STREAM.

    Export one strategy entrypoint, e.g. TcpPortStrategy.

Key requirements:

    The geode name must be unique.

    The driver must export DRIVER_TYPE_STREAM.

3.2 Main ASM file structure

Base it on Driver/Stream/Netstr/netstrMain.asm.
Mandatory entry points to implement:

    DR_STREAM_OPEN

    DR_STREAM_WRITE

    DR_STREAM_CLOSE

    DR_STREAM_SET_NOTIFY (even if it’s a stub)

    STREAM_ESC_LOAD_OPTIONS

Context storage

Create a per‑open context struct in dgroup or segment:

    socket handle

    resolved address (if cached)

    connection state flag

    pointer/offset to host string, port

    optional error state

Do not use large buffers; keep I/O in small chunks (≤ 8 KB).
3.3 STREAM_ESC_LOAD_OPTIONS behavior

This is where you parse configuration. Two options:
Option A: customPortData (binary blob, 128 bytes)

    Define layout, e.g.:

offset  size  field
0       1     version
1       1     flags
2       2     port (word)
4       1     hostLen
5       n     host bytes (ASCII, not null‑terminated)

    Read blob passed by spooler from CPP_info into local storage.

    Validate version and hostLen ≤ max.

Option B: direct INI keys (more human‑readable)

    Use InitFileReadString / InitFileReadInteger in driver.

    Keys in printer category:

        tcpHost

        tcpPort

        tcpTimeout (optional)

    If key missing, return error to spooler.

    If you want UI later: INI keys are easier to bind to text fields.

3.4 DR_STREAM_OPEN

Steps (use socket library APIs; see WebServ/DHCP ASM patterns):

    Ensure TCP/IP domain available

        Use SocketOpenDomainMedium if needed (see Library/Resolver/resolver*.asm).

    Create socket

        SocketCreate(SDT_STREAM)

    Resolve host (if host is a name)

        SocketResolve or SocketCreateResolvedAddress

    Connect

        SocketConnect

    Configure

        SocketSetIntSocketOption for send/recv buffers (e.g., 8 KB)

If any step fails: return error in carry/AX (match style in existing stream drivers).
3.5 DR_STREAM_WRITE

    Input data buffer from spooler.

    Use SocketSend.

    Handle partial send (loop until count sent or error).

    Return count sent or error.

3.6 DR_STREAM_CLOSE

    SocketClose (or SocketCloseSend if required).

    Clear state.

    Release any memory handles.

3.7 DR_STREAM_SET_NOTIFY

    Stream API expects notify support; implement minimal stub or pass to StreamStrategy if required.

    See Driver/Stream/Parallel/parallelMain.asm for how they delegate.

4) Wiring to spooler (INI + printer driver)
4.1 Enable Custom Port in printer driver

Printer drivers list connection types in:

    Include/Internal/printDr.def (PrinterConnections)

    Ensure PC_CUSTOM is enabled.

If driver already allows Custom, nothing to do.
4.2 Add custom port data in INI

In printer’s INI category:

Option A: customPortData

customPortData = <binary blob>

(You’ll need a tool or helper to write raw binary; use in test builds.)

Option B: explicit keys

tcpHost = printer.example.com
tcpPort = 9100

5) Optional UI: TCP/IP options dialog (advanced)

If you want a UI similar to “Serial Port Options”:
5.1 Identify current serial options UI

    Library/Spool/UI/uiPrintControl.asm contains logic that enables/disables the serial options button.

    Look for the port‑type handling logic and follow its patterns.

5.2 Add TCP/IP UI objects

    Add a dialog with:

        Host field

        Port field

        Timeout field (optional)

5.3 Enable/disable TCP/IP options button

    Hook into the same port selection logic.

    If port type is PPT_CUSTOM, enable the TCP/IP dialog button.

5.4 Save settings to INI

    On dialog apply, write keys (tcpHost, tcpPort, tcpTimeout) in printer’s INI category.

    Alternatively, pack and write customPortData (harder for UI).

6) Recommended reference files (exact path list)

Stream driver skeletons

    Driver/Stream/Netstr/netstrMain.asm

    Driver/Stream/Parallel/parallelMain.asm

    Driver/Stream/Serial/serialMain.asm

Spooler custom‑port flow

    Library/Spool/Process/processCustom.asm

    Library/Spool/UI/uiPrintControl.asm

    Include/Internal/spoolInt.def

Socket API

    Library/Socket/socketApi.asm

    Library/Socket/socketConnection.asm

    Library/Socket/socketPacket.asm

ASM socket usage examples

    Appl/Test/WebServ/webserv.asm

    Library/DHCP/dhcpMain.asm

    Library/Resolver/resolver.asm

    Library/Resolver/resolverComm.asm

7) Minimal “connect + send + close” flow (ASM style guide)

From best references (WebServ + DHCP):

    Resolve:

        Use SocketResolve or SocketCreateResolvedAddress

    Create:

        SocketCreate(SDT_STREAM)

    Connect:

        SocketConnect

    Send:

        SocketSend with job data

    Close:

        SocketClose

Follow error handling patterns from webserv.asm or dhcpMain.asm.
8) What the AI agent must deliver (exact checklist)

- New driver directory Driver/Stream/TcpPort/
- .gp for stream driver
- TcpPortStrategy implementing all required entry points
- STREAM_ESC_LOAD_OPTIONS parsing config
- TCP socket open/write/close using Library/Socket APIs
- Proper error returns (matching stream driver conventions)
- INI key support or customPortData parsing
- (Optional) Printer UI dialog for TCP/IP settings

9) Why this works without spooler changes

    processCustom.asm is already designed to load custom stream drivers.

    customPortData is already passed into your driver.

    Port selection logic already allows “Custom.”

Your driver simply becomes the custom port’s stream handler.