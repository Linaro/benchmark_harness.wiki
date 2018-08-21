# Machine Model

For now, machines have nothing special. They're just identifiers for the architectures that we support.

Later on, they'll be passed onto compilers and benchmarks for special handling of options and parameters as well as validating output. They'll also represent more specific machines, identifying micro-architecture, number of cores, optimal distribution of tasks (when we have taskset support), etc.