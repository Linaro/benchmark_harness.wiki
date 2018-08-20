# Benchmark Model Layout

The model has a core class (BenchmarkModel) which implements most of the core logic.

Current assumptions:
* Make based build system, which will clearly need update once we have something else
* Make flags are local to benchmark, users don't need to update (other than via special flags)
* Running is simply a matter of [ exec + flags ], which will need space for environment settings between runs
* A single binary is produced, with a default name (which is then renamed to job name, etc)

Any benchmark that needs to be added that doesn't follow these rules will need to update the core model.

# Adding a new Model

The model files need to remain simple, and the core model is the one that needs most logic. With this in mind, adding a new model (new benchmark) should be as simple as:

1. Copying an existing file to "mybench_model.py" and call it "mybench". This is the name that the controller will look for, so if the name doesn't match with the file name, it won't find it.
2. Change the __init__ parameters to match your benchmark.
3. Rename the OldBenchParser class to MyBenchParser and update the regular expressions to search for interesting results in the STDOUT. This will be collected in YAML format and saved for later.
4. Implement the prepare method, by downloading/cloning the sources, and making sure the build process can just start as is.