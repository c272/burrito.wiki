There are several console arguments that can be passed to Burrito to change how the final C# project is generated. Below is a comprehensive list.

| Full Name | Flag Name | Usage | Purpose |
| --------- | --------- | ----- | ------- |
| GenerationPath | `p` | `-p folder\` | Sets burrito to generate the C# project at the supplied folder. |
| SchemaPath | `s` | `-s schema.json` | Tells burrito where the schema is in the current folder, if it can't find it. |
| CompileMode | `c` or `dll` | `-c` or `-dll` | This will cause burrito to only generate a `.dll` file, and no project code. |
| Verbosity | `v` | `-v [0-4]` | Sets the verbosity of console logging, from 0-4. 0 is no messages whatsoever, 1 is only critical errors, 2 is errors and warnings, and 3-4 are used for debug purposes. |
| IncludeDebugInformation | `debug` | `-debug` | Includes `.pdb` and `.xml` information **when generating in compile mode**. |
| IgnoreNamingConventions | `nnc` | `-nnc` | Stops burrito from automatically upper-casing the first letter of properties in classes, to follow the C# naming format. |
| GenerateAsyncAndSync | `aas` | `-aas` | Will cause all async methods to have their synchronous counterparts generated directly underneath in all APIs. |
| GenerateNuspec | `nuspec` | `-nuspec` | Generates a nuget specification file (`.nuspec`) along with the project for packing the wrapper into a NuGet package. |