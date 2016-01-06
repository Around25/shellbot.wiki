# Roadmap

## Todo
- The tool should allow multiple plugins to be integrated as commands for the configuration.
- The tool should allow the display of a status check for each server
- The status should show if the servers are online and reachable
- The status should show if the servers are in the correct state (check if all commands have run successfully of if a service is running)
- The tool should allow all output from the servers to be logged for later review
- Add tests for all features and components

## Initial Version v0.1.0 - Done
- **Testing required** - The tool should allow the user to connect to a remove server using ssh by using the ssh agent
- Load the configuration file by the tool and execute the commands on each server in the configuration (HCL, YAML, JSON, TOML supported due to Viper integration)
- Create a cli application that can serve as a basis for the shellbot tool
- Create an example of a configuration file with at least two ssh servers to connect to and multiple commands
- The tool should allow the user to copy a file from the server to the local environment
- The tool should allow the user to connect to a remove server using ssh by using a username and password
- The tool should allow the user to connect to a remove server using ssh by using a private key
- The tool should allow the remove execution of one or more commands on a server
- The tool should allow the user to copy a file from the local environment to the server
- The tool should allow the user to copy an entire directory from the local environment to the server
- The tool should allow the user to copy an entire directory from the server to the local environment