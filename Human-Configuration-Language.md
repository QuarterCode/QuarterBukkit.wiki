This page contains a documentation of the Human Configuration Language (HCL) used for QuarterBukkit.

HCL is insipred by YAML for easy learning. So if you know the basics of YAML, you can use HCL (I hope so).

# Introduction

HCL ist basic structured like YAML. First, I want to give an example:

    Config:
        Messages:
            # This is the message shown when you start the plugin
            Start-Message: This is a simple text without " and "!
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
* Comments starts with a hash: `# What is the maximal value XYZ`
* Segments starts with a key and a colon: `Config:`
* Key-Value-Pairs starts with a segment marker and the value behind: `Threads: 10`
* Lists starts with a segment marker and a list of entries in new lines.

There are also different amazing improvements for humans:
* You can set comments while generating a configuration.
* You can use spaces and special characters (like ä, o, ü in German) in the keys and the values.
* You don't have to mark strings with "".
* You can use every datatype in a list (if configured)