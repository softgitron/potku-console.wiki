A brief overview of the scope for each seperate module. More detailed technical documentation will be found in dedicated files for each component.

### Core

- Facilitates communication between the modules
- Handles (almost) whole state of the application
- Handles database access and permission checks
- Process commands from internal IPC API

### REST

- Custom component that handles REST calls
- Converts REST calls into standard IPC calls

### Cloud modules

- Responsible for communicating with cloud provider (provision service) specific APIs
- Each modue is dedicated for specific cloud provider
- Controls the remote VM's / container's startup, shutdown and configuration

### Service modules

- Controls the server software inside the remote VM / container
- Each instance is dedicated to a specific type of service (game server, http server, etc.)
- Components are stateless and query their state from the core
- Listens for and responds to communications from (game) clients and (game) servers