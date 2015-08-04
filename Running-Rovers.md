## Running the Rover:

#### start lookup
`java -jar lib/aslookup.jar 8080`
#### start server
`java -jar lib/asstartup.jar -L http://localhost:8080 <myworld>`

#### start monitor
`java -jar lib/injector.jar agents/rover-monitor-0.0.1.jar <myworld>`
#### start agent
`java -jar lib/injector.jar agents/rover-agent-0.0.1.jar <myworld>`