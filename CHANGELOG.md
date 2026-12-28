This build is eMule 0.72a with the changes below, compiled for x64, Win32 and ARM64.

### Uploads

- **Disk read errors:** a disk read that fails or never completes stops only the upload it was for; the other uploads go on. In 0.72a a single failed read stopped every upload until eMule was restarted.
- **Troubled files:** a shared file whose reads fail or take 20 seconds or more is set to Very low upload priority until the user changes it. The time the PC spends asleep during a read does not count. The log names the file, the range and the error. A shared file that cannot be opened is reported in the log as well.
- **Cancelled reads:** when an upload ends while one of its reads is still pending, the file is not marked as faulty and its priority is not lowered.
- **Slot handover:** a client that eMule told to stand down is not given an upload slot again while that same connection is still open, unless it asks for one. Meanwhile its score does not end any other upload.
- **Complete sources:** the count of complete sources for a shared file now includes the first part of the file.

### Downloads

- **Write failures:** a download whose data cannot be written is paused instead of set to error, and the data already received stays in memory. A full or failing disk pauses every download on it; downloads on other disks go on. With the disk space check on, a full disk is handled as in 0.72a: the downloads are paused for lack of space, and they resume on their own once there is room again only if the minimum free space is 0; otherwise they are resumed by hand.
- **Resuming:** a download paused by a write failure starts writing again when it is resumed by hand, beginning with the data that could not be written before. Until then it stays paused, also after eMule is restarted: the option that starts the next paused file when another one completes passes over it.
- **Periodic flush:** the periodic flush of download data to disk runs in the background, so a slow disk no longer freezes the window.
- **Completion:** when a download completes, the final hash check starts only after all of its data has reached the disk.
- **Cancelling during disk work:** a download that is cancelled, or a shared file that is replaced by a new copy, while its data is still being written or read leaves memory only once that work has ended. Before, the disk threads could go on using freed memory, a possible cause of random crashes.
- **Closing with downloads running:** data received but not yet on disk when eMule closes is now always recorded as missing and downloaded again. Before, some of it was recorded as present, and the part it belonged to turned out corrupt after the restart.
- **Reserved names:** a download whose name is a reserved Windows device name (CON, NUL, COM1…) no longer overflows a buffer when it completes.

### PowerShare

- **Per-file switch:** a complete shared file can be set to PowerShare. Requests for it go ahead of the normal upload queue.
- **When it is refused:** PowerShare is refused for a file that many others already have complete. It is allowed while some part is seen on at most one of the clients asking for it, or while the complete sources are no more than its parts.
- **Low priority:** a file whose upload priority is set by hand to Low or Very low is held out of PowerShare until the priority is raised, and the log says so, also when PowerShare is switched on for a file that already has such a priority.
- **Keeping the slot:** a PowerShare client keeps its slot while nobody who ranks above ordinary clients is waiting. A LowID client that is not connected no longer holds a slot back.
- **MorphXT settings:** the PowerShare setting stored by MorphXT in `known.met` is read. The one stored in `part.met` counts from the first start after the download has completed.

### Network

- **Port mapping:** port mapping (UPnP IGD, NAT-PMP, PCP) is done with libplum. The two methods of 0.72a, MiniUPnP and the Windows UPnP service, have been removed, along with the two Tweaks options of the latter. With `BindAddr` set in `preferences.ini`, the ports are mapped to that address, through the router of its network.
- **libplum update:** libplum is built from its current upstream version, which brings its latest fixes to UPnP, HTTP and PCP handling.
- **Windows Firewall check:** at startup eMule checks whether Windows Firewall lets other clients reach its TCP and UDP ports, and the log says which rule or network profile allows or blocks each port.
- **Firewall bar:** if inbound connections are blocked, a bar at the top of the window offers «Allow», which adds the needed rules with administrator rights, or «Ignore». A block rule limited to some remote addresses is left as it is, so those addresses stay blocked.
- **Turning the check off:** the check can be turned off in Options > Connection ("Check Windows Firewall", on by default). Turned off, eMule does not read the firewall rules and shows no bar; the change takes effect at once.
- **Send after close:** a network send that completes after its connection has already closed no longer writes into freed memory. This was a cause of random crashes.
- **Stalled sends:** a connection through a proxy, and the UDP requests to servers, no longer stop sending when the network becomes ready again at the very moment a send has to wait. Before, nothing more could be sent on them.
- **Short UDP packets:** a UDP packet from a server too short to hold an opcode is no longer read past its end.
- **IP filter through the buddy:** a firewalled client no longer answers a request that its Kad buddy forwards from a filtered address or a banned client. Before, it replied and updated that client's place in the upload queue.
- **UDP requests from clients not in the queue:** a client that asks for its place in the upload queue over UDP is now matched by its address as well when its port is not the expected one. Before, the only client waiting in the queue could be mistaken for the sender, and with two or more waiting the log wrongly reported several clients with the same IP.
- **Filter:** general improvements to the loading of the filter; a file that is not valid no longer replaces the one in use.
- **Kad buddy for several LowIDs:** a client with a HighID can be the Kad buddy of up to 4 LowID clients at the same time, instead of one. Each request is passed on to the LowID it is meant for. Only one client is served for each IP address. The number is `MaxServedBuddies` in `preferences.ini`, from 1 (as in 0.72a) to 128.
- **Who is served:** My Info shows how many LowID clients are served as a buddy. Network Information, opened by a double click on the connection state in the status bar, also lists them, with the time since they connected and the number of requests passed on.
- **Several LowID sources behind one buddy:** the limit on the callback requests accepted from one address grows with the number of LowIDs served, so a client that wants more than one of them is not refused or banned for it.
- **Requests for an aMule LowID:** aMule before 3.2.0 writes its buddy ID in a different byte order, so the requests of eMule for it were lost. When the LowID it serves is an aMule, eMule recognises both orders and passes the request on with the ID that the LowID expects.
- **Obfuscated Kad callbacks:** a callback request sent through a Kad buddy now carries the user hash of the client that asks, so the LowID can open an obfuscated connection to it, as it could already through the eD2K server. eMule sends its hash when it downloads, uses the one it receives when it is the LowID, and passes it on when it is the buddy. The messages are those of aMule and eMule Qt.
- **Clients without the hash:** the hash is only an offer. With a client or a buddy that does not know it everything works as before, and a connection that comes back without obfuscation is accepted, unless only obfuscated connections are allowed in Options > Security.

<!-- Left out of the build, see EMULE_SKIPPED_PATCHES in CMakeLists.txt
### NAT traversal (beta)

- **Downloads between two LowIDs:** two LowID clients logged in to the same eD2K server can now transfer files to each other; in 0.72a a LowID could not reach another LowID at all. They open a direct UDP path through their NATs (hole punching).
- **Transport:** the eD2K connection runs unchanged over that path, on the client UDP port that Kad uses, carried by KCP as it would be by TCP. Speed limits, queues and obfuscation work as over TCP.
- **NAT discovery:** at startup eMule checks its NAT with public STUN servers, using the natd library, right after UPnP and before connecting to the server and Kad. It takes a few seconds, at most a minute. With `BindAddr` set, the probes go out from that address.
- **Startup wait:** until the check is over the Connect buttons are disabled, and the automatic connection starts when it ends. The status bar says so while it lasts: eMule's own notice while UPnP sets up the ports, then «Checking the NAT, please wait...», and at the end «Connecting» or, without the automatic connection, «eMule ready». The server login then announces whether other LowIDs can punch through to this client.
- **Log:** the log gives the public address found and whether downloads between LowIDs can use hole punching. With verbose logging on, it also gives the kind of NAT and each step of a punch.
- **Turning it off:** a user with forwarded ports can turn it off at the bottom of Options > Connection ("Use NAT traversal between LowIDs", on by default). From the next start there is no check and no wait.
- **STUN servers:** the servers are read from `config/stun.dat`, one `host:port` per line. If the file is missing or lists fewer than 3 servers, a built-in list is used.
- **Through the server:** the request to punch goes through the eD2K server, by the NAT callback of Lugdunum servers, when both clients are logged in to it, as eMule does for its callbacks. Kad is not used: a LowID source found only through Kad, or on another server, stays out of reach as in 0.72a.
- **Mobile networks:** a client whose NAT picks a new port for each destination, inside a block of ports (as many mobile CGNATs do) or in sequence, can now be punched to by a client whose NAT keeps the same public port.
- **Port search:** that client tries first the port the server saw, then the ports nearest to it, more at each round, with no assumption on how an operator lays out its ports.
- **Retries:** a request with no answer goes once more after 3 seconds. A punch that times out fails as a TCP connection that times out, and the source is asked again later, as described under Failed punches.
- **Failed punches:** a LowID source whose punched connection fails stays in the download's sources, instead of being dropped and blocked for 30 minutes as an unreachable source. It is asked again 2, 5, 15 and 29 minutes after each failure in turn; if the attempt after 29 minutes fails too, it is treated as eMule treats any source it cannot connect to. This holds only while the punch itself fails: a connection that breaks after the punch succeeded is handled as before, as is a HighID source. A try that our own side could not start (the request could not go to the server, or too many punches were already under way) does not count: the source is asked again after the same delay.
- **Filters:** the IP filter and the list of banned clients apply to the addresses a punch goes to or comes from, as they do to any other connection.
- **Closing eMule:** the transfers that go through a punched UDP path now end at once on the other side, as TCP connections do, instead of after about 45 seconds of silence.
- **Limits:** two clients whose NATs both pick a new port for each destination cannot reach each other, nor can a client whose NAT picks ports at random from its whole range. Such a client stays a plain LowID.
-->

### Web interface

- **HTTPS on 64-bit:** HTTPS works on 64-bit builds. TLS was given only half of the socket handle.
- **Certificate files:** the HTTPS certificate and key can be in any folder. A folder whose name has characters outside the system code page kept HTTPS from starting.
- **Column changes:** a column change with an out-of-range index is ignored instead of writing outside the settings.
- **Search results:** file names in the search results are escaped, so a name with HTML characters can no longer alter the page.
- **Pages built in one place:** the pages are built in eMule's main thread, which owns the transfer lists and the sessions, instead of in one thread per connection at the same time. Each connection still sends its page from its own thread, so a slow or stuck connection holds up only itself. A web search no longer waits two seconds for its first results; they show on the next page.
- **Session IDs:** a session ID is 63 bits from the system's cryptographic random generator instead of a small number derived from the login time.
- **Server texts:** the name, address and version of a server are escaped in the pages, like the other texts that come from the network.
- **Transfer page:** the transfers page opens when a part of a download has 13 or more sources. The progress bar of that part was given an end-of-text character instead of its colour, and the page was not built.
- **Large pages:** a page or file that the connection can take only in part is sent to the end. Over HTTP the connection could be closed halfway, or the rest was never sent and the page hung; over HTTPS a large page could arrive corrupted, and a connection that broke while sending kept a thread busy at full CPU.
- **Pages cut short under Wine:** the web interface sends with overlapped sockets, like eMule's other connections, and each send takes all its data or fails. Under Wine, a page larger than what the connection could take at once stopped partway and the thread of that connection stayed blocked until eMule was closed; on ARM64, with the socket alone made overlapped, the end of such a send closed eMule. A page goes out in pieces of at most 64 KB, and one that has not gone after a minute closes its connection.
- **From http:// to https://:** with HTTPS on, a browser that opens the web interface with http:// is sent to the same address over https://. It used to get no answer.
- **Stalled HTTPS connections:** a connection that stops partway through the HTTPS handshake no longer keeps a processor core busy; it is closed after 30 seconds. After an HTTPS read error the connection is closed at once instead of staying open until the browser closes it. Failed logins are counted against the address they came from; before, that address was read from freed memory.

### Stability

- **Thread shutdown:** the threads of the port mapping and of the web interface are stopped by waiting for them to end, not by killing them.
- **Long uptime:** the Windows millisecond counter that eMule's timers use goes back to 0 every 49.7 days of Windows uptime, and fast startup does not reset it. Around that point the connections could all be dropped at once, and a timer could stop until eMule was restarted. The timers now work across it.
- **Kad callback:** sending a message, asking for the shared files or connecting to a friend no longer closes eMule when the other client is a LowID found through Kad that is no longer a source of ours. The connection now fails instead, as for any LowID that cannot be reached.
- **Closing right after the start:** eMule closed before it has loaded the server list and the saved searches no longer saves them empty.
- **Compressed blocks:** compressed blocks from sources are unpacked within the size of their block; data that does not fit is refused earlier.
- **Names in the log:** a server name, a download name or the path of the web interface template that contains a percent sign is written to the log as it is.
- **Client credits:** a record of `clients.met` whose key is longer than 80 bytes is left out when the file is read, instead of being copied past the end of its buffer.
- **Kad searches:** a Kad search that fails while starting is removed cleanly.
- **Shared files list:** the threads that read files from disk no longer look up a shared file while the list is being changed, a possible cause of random crashes.
- **Log:** the parts of eMule that add a line to the log no longer wait while the earlier lines are being written.
- **Ignored errors:** errors that were silently ignored are now written to the debug log.
- **ARM64 safety:** on ARM64, values shared between threads and data read from network packets at odd addresses are handled safely.
- **Packet logging:** detailed packet logging no longer reads past the end of a short packet.

### Security

- **Exploit protection:** eMule and the libraries in it are built with Control Flow Guard, and on x64 and Win32 eMule is marked compatible with the CET shadow stack.
- **Exception handling:** on x64, the points where eMule goes on after an exception are checked too (EH Continuation Guard), which completes the CET shadow stack.
- **Stricter checks:** eMule and its libraries are built with the additional security checks of the compiler (`/sdl`) and with the bounds checks of the C++ standard library.
- **DLL loading:** the system DLLs are loaded from the system folder only. The language DLLs, `unrar.dll` (`unrar64.dll` on 64-bit) and `MediaInfo.dll` are loaded from the folder of eMule only: a MediaInfo installed elsewhere is no longer used, unless its DLL is copied next to `emule.exe`. Unless eMule itself runs from a network share, DLLs on network paths are refused.
- **Memory:** on Windows 10 version 2004 or later, eMule uses the segment heap, which is more resistant to memory corruption.
- **Fonts:** only the fonts in the system font folder are used, not those installed for one user only.

### Windows and Wine

- **Windows 10 or later required:** Windows XP, Vista, 7 and 8 no longer receive security updates, a risk for a program exposed to the network. This build targets Windows 10, which still has extended support.
- **Old systems removed:** the code for the older systems has been removed: old firewall opener, run-as-user, legacy UI paths, version checks.
- **Current Windows calls:** Windows calls that were looked up at runtime for old systems are now called directly, and deprecated ones are replaced with their current equivalents.
- **Wine:** Wine 11.0 is supported; it is the version this build is tested with. Under Wine, the web interface no longer stops accepting connections for the rest of the session, a banned client that keeps sending data no longer keeps the interface busy, and the error text of a failed ping no longer makes eMule exit.

### Languages

- **Translations:** wrong strings fixed and missing strings added in the translations.
- **New strings:** the texts of the Windows Firewall check and of the filter are translated into 31 of the 35 languages; the other four show them in English.

### Build

- **Toolchain:** built with C++23, Mbed TLS 4 and the current Windows SDK. Native ARM64 build.
- **Warnings:** a large set of compiler warnings fixed: format strings, uninitialized variables, pointer-width casts and others.
- **Debug symbols:** each build also produces `emule.pdb`, kept with the build output and not shipped in the release zip, so that an address from a running eMule can be traced to its function.
- **Third-party licenses:** the licenses of the libraries built into eMule are in the `licenses` folder.
