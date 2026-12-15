Packet search:
- Packets can be searched using their sequence number, or packet content. For packet content, strings, regex, display filter and hex can be used, although strings and regex are used the most. 
Filters:
- Apply as filter:  right-click a field in packet details, Wireshark writes the display filter for that value. Filter using values and protocols.
- Conversation filter: Shows all related packets
- Prepare as filter: allows combining with other filters
- Apply as column: Adds new column to the packet list pane
- Follow stream: Shows the entire stream of information on the application level, blue for server-side and red for client-side.
- Display filters:
	- Filter by protocol: just enter the name in the bar
	- port: `protocolName.port==<portNumber>`
	- IP Address: `ip.addr == <IP address>`