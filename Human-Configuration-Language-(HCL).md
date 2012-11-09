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
            # What are the possible values for ZYX?
            Possible Values:
            - 342
            - 235.3
            - Hi, I'm a text

The basic things:
* Comments starts with a hash: `# What is the maximal value XYZ`.
* Segments starts with a key and a colon: `Config:`.
* Key-Value-Pairs starts with a segment marker and the value behind: `Threads: 10`.
* Lists starts with a segment marker and a list of entries in new lines.

There are also different amazing improvements for humans:
* You can set comments while generating a configuration.
* You can use spaces and special characters (like ä, o, ü in German) in the keys and the values.
* You don't have to mark strings with "".
* You can use mathematical expressions in values: `Timeout: 10 * 1000`.
* You can use human-readable formatted numbers: `Maximal Value: 10 000.5`.
* You can use variables in values (they are global, for sections or for values): `Start-Message: Starting $plugin$`.
* You can use every datatype in a list (if configured).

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
            # What are the possible values for ZYX?
            Possible Values:
            - 342
            - 235.3
            - Hi, I'm a text
            Possible Values.type: List > Number, String

The basic things:
* The same structure as HCL.
* Comments which are written above a line are generated into the config.
* Allowed types for values are defined with `KEY.type: TYPE` (see below for types).

HDL Types
---------

You can use this primitive datatypes for describing a value:

| Primitve Datatype | Description                                                                          |
|-------------------|--------------------------------------------------------------------------------------|
| Integer           | A normal integer without point (will be the optimal datatype in Java, not only int). |
| Number            | A number with or without point (will be the optimal datatype in Java).               |
| String            | A string (character array) without "".                                               |

Example: `Threads.type: Integer`.
Of course, you can define more than one datatype for a value type. Then you have to write all datatypes splitted with commas: `Number, String`.

There are also some complex datatypes which contains primitive datatypes:

| Complex Datatype | Description                                                                          |
|------------------|--------------------------------------------------------------------------------------|
| List             | A list which lists some primitive datatypes                                          |

You can set complex datatypes with: `COMPLEX > PRIMITIVE`. Example: `Possible Value.type: List > Number, String`.