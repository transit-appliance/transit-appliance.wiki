# Arrivals Queue Manager

The Arrivals Queue Manager is the heartbeat of our family of arrivals display applications. It is responsible for:

* Periodically requesting updates of arrivals
* Keeping list of pending arrivals and 'aging' them until newer information arrives
* Health 'heartbeat' reporting back to our servers
* Triggering repaints of user display