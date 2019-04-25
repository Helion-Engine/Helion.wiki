# Developer Frequently Asked Questions

* [Finding all the command line arguments](#Command-Line-Arguments)

# Command Line Arguments

The command line arguments are located in the utility folder within the CommandLineArgs class. All the fields are documented with what kind of options are available. The library currently in use will make the fields annotated by `[Option]` attribute use the lower case version of the field name. It will also print out every command line argument option if you pass something wrong to it, so that's another way to view all the options.