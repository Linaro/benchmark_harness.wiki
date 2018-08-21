# Compiler Model Layout

Compiler models are wrappers to toolchains, verifying their versions, holding library/binary paths, and default flags for compiling benchmarks.

Later they'll be passed onto benchmark models to identify specific variables, paths, and result validation.

# Adding a compiler

Just copy and paste an existing model into a file "<compiler_name>_model.py" and update the variables accordingly. This will allow you to call --toolchain=<compiler_name> and use its special flags, binary paths, etc.