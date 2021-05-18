A brief overview of the scope for each seperate module. More detailed technical documentation will be found in dedicated files for each component.

### Core

- Facilitates communication between the modules
- Handles database access and permission checks
- Can take direct commands from the REST API

### Cloud modules

- Responsible communications to the provider's services
- Each instance is dedicated to a specific cloud provider
- Controls the remote VM's / container's startup, shutdown and configuration

### Service modules

- Controls the server software inside the remote VM / container
- Each instance is dedicated to a specific type of server
- Server-specific data is located inside these modules
- Listens for and responds to communications from users