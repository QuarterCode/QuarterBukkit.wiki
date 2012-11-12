This page contains a documentation of the Human Configuration Language (HCL) used for QuarterBukkit.

HCL is insipred by YAML for easy learning. So if you know the basics of YAML, you can use HCL (I hope so).

Structure
=========

HCL ist structured like YAML, but simpler. First, I want to give an example:

    Config:
        Messages:
            # This is the message shown when you start the plugin
            Start-Message: Starting $plugin$
        values:
            # How many threads should the plugin use?
            Threads: 10
            # What is the maximal timeout for connecting (in milliseconds)?
            Timeout: 10 * 1000
            # What is the maximal value XYZ?
            Maximal Value: 10 000.5
            # Custom Kits
            Kits:
                - Basic:
                    - 1
                    - 3
                    - 5
                - Advanced:
                    - 2
                    - 4

The basic things:
* Comments starts with a hash: `# What is the maximal value XYZ`.
* Segments starts with a key and a colon: `Config:`.
* Key-Value-Pairs starts with a segment marker and the datatype value behind: `Threads: 10`.
* Data structures (like a list) starts with a segment marker and contains some datatypes, other datastructures or segments in new lines which starts with `-`.

There are also different amazing improvements for humans:
* You can set comments while generating a configuration.
* You can use spaces and special characters (like ä, o, ü in German) in the keys and the values.
* You don't have to mark strings with "".
* You can use mathematical expressions in values: `Timeout: 10 * 1000`.
* You can use human-readable formatted numbers: `Maximal Value: 10 000.5`.
* You can use variables in values (they are global, for sections or for values): `Start-Message: Starting $plugin$`.
* You can use different datatype in a datastructures.

HCL Description Language (HDL)
==============================

The Human Configuration Language Description Language (HDL) is for descripting a valid HDL configuration. Sample uses are the validating of configuration files, or the generation.
Here I will start with an example for the configuration above:

    Config:
        Messages:
            # This is the message shown when you start with the plugin
            StartMessage: Successfully enabled $plugin$!
            StartMessage.type: String
        Values:
            # How many threads should the plugin use?
            Threads: 5
            Threads.type: Integer
            # What is the maximal timeout for connecting (in milliseconds)?
            Timeout: 10 * 1000
            Timeout.type: Integer
            # What is the maximal value XYZ?
            Maximal Value: 20 000.3
            Maximal Value.type: Number
            # Custom Kits
            Kits:
                - Basic:
                    - 1
                    - 3
                    - 5
                - Advanced:
                    - 2
                    - 4
            Kits.type: List > List > Integer

The basic things:
* The same structure as HCL.
* Comments which are written above a line are generated into the config.
* Allowed types for values are defined with `KEY.type: TYPE` (see below for types).

HDL Types
---------

You can use this datatypes for describing a value:

| Datatype | Description                            | Example Definition    | Example        |
|----------|----------------------------------------|-----------------------|----------------|
| Integer  | A normal integer without point.        | type: Integer         | 10 * 1000      |
| Number   | A number with or without point.        | type: Number          | 2432.45        |
| Boolean  | A boolean value (True or False)        | type: Boolean         | True           |
| String   | A string (character array) without "". | type: String          | This is a text |

You can use mathematical expressions for the numeric datatypes (Integer & Double).
Of course, you can define more than one datatype for a value type. Then you have to write all datatypes splitted with commas: `Number, String`.

There are also some data structures which contains primitive datatypes:

| Data Structure | Description                                   | Example Definition                       |
|----------------|-----------------------------------------------|------------------------------------------|
| List           | A list which lists some datatypes or segments | List > List > Number, String < , Integer |

If you set the type of a datastructure, you always add the .type on the outer datastructure if you have nested lists (used in the example above).
Maybe you're a bit disappointed of the Example Definition. Here how you would read the types of the List-Example:

    List
    >
        List
        >
            Number
            String
        <
        Integer

The `>` means: Got into the datastructure and set the types. The `<` means: Go back to the datastructure before.
I hope, you understand that: It's important!