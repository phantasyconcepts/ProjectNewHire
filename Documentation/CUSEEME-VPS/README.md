# The CU-SeeMe Style Video & Presentation System

What made CU-SeeMe iconic was the **reflector model**: lightweight, low-friction, drop-in multi-pane rooms where anyone could broadcast or lurk without scheduling a formal meeting. Today, that maps directly to a **WebRTC Selective Forwarding Unit (SFU)**:

### 1. **The Modern Reflector:** 
* Options
	* **LiveKit**
	* **mediasoup**
	* **Janus** 
	* rolling our own WebRTC media server. 
* An SFU receives one stream from each broadcaster and selectively forwards it to viewers (handling adaptive bitrates and simulcast automatically).


### 2. **CU-SeeMe UX:** 
Persistent, topic-based rooms (e.g., `#java-architecture-lounge`, `#remote-hiring-fair`) with tiled, optionally low-framerate/low-bandwidth video grids and push-to-talk or open audio.

### 3. **Presentations:** 
Use `getDisplayMedia()` for screen sharing, and push synchronized slide decks or collaborative canvas/whiteboard updates over **WebRTC Data Channels** or WebSockets (far lighter on bandwidth than streaming full 1080p video of static slides).

### 4. **NAT Traversal:** 
We must run **STUN/TURN** servers (e.g., `coturn`) so users behind strict corporate firewalls can actually connect.

---
