A brief overview of the scope for each seperate module. More detailed technical documentation will be found in dedicated files for each component as the planning progresses.

### Core

- Facilitates communication between the modules
- Handles (almost) the whole state of the application
- Handles database access and general permission checks
- Processes commands from internal IPC API

### REST

- Custom component that handles REST calls
- Converts REST calls into standard IPC calls

### Cloud modules

- Responsible for communicating with the cloud provider (provision service) specific APIs
- Each module is dedicated to a specific cloud provider's infrastructure
- Controls the remote VM's / container's startup, shutdown and configuration

### Service modules

- Controls the server software inside the remote VM / container
- Each instance is dedicated to a specific type of service (game server, http server, etc.)
- Components are stateless and query their state from the core
- Listens for and responds to communications from the (game) clients and (game) servers