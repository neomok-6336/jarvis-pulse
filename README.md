# jarvis-pulse

Dead-man switch: a home Mac mini writes a heartbeat into the repo variable `MAC_PULSE`;
the scheduled workflow fails (and notifies) when the heartbeat stops.
No code from the Mac lives here.
