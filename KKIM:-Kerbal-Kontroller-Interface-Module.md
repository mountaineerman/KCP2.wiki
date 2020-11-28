# main Pseudocode:

## Initialize

* Establish connection to kRPC
* Establish connection to kMega
* Establish connection to Phone

## Loop

### Connections
* Confirm connection to kRPC
* Confirm connection to kMega
* Confirm connection to Phone
* Confirm connection between Arduino Mega and Arduino Nano

### Refresh
* Fetch latest KSP system state
* Fetch latest kMega
* Update KKIM object state based on KSP and kMega states

### Send
* Send packet to kMega
* Send control signals to kRPC
* Send packet Phone

### Idle