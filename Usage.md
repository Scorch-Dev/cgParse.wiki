# cgParse

cgParse is a chaotic-good-aligned command line argument parser that we've developed for Sentinel. This document will get you up and running on how to use cgParse to parse arguments, and give a high-level overview of some of the core concepts and themes of the library.

We wrote cgParse in-house, and it was designed with Python's argparse library in mind. The idea is that you should be able to design command parsers with easily-created and customizable arguments, which are automatically parsed to the destination data-type. Then when the parse is run, the library ensures that the command line arguments are well-formed, and uses your pre-defined command template to parse the provided cli arguments.

### Table of Contents

* [Example](#example)
* [Major Concepts and Class Types](#major-concepts-and-class-types)

## Example

Here's a quick example of the power of cgParse's command system to give you an idea. 

    //ParseTest.cs
    using cgParse;

    static int Main(string[] args) {

        // define our predicate for the parser
        Command myCommand = new Command("ParseTest.cs"){

        // define some (optional) arguments
        OptionDescriptor fooOpt = new OptionDescriptor("foo", ArgData.DataType.Bool, helpText: "Whether or not to foo");
        OptionDescriptor barOpt = new OptionDescriptor("bar", 42f, helpText: "The weight of bar as as a float");
        ArgDescriptor bazPos = new ArgDescriptor("baz", ArgData.DataType.StringArray, minArgs: 1, maxArgs:2)

        // add the arguments to the parser
        myCommand.AddOption(fooOpt);
        myCommand.AddOption(barOpt);
        myCommand.AddPositional(bazPos);

        // parse the args and do something with them
        ParseResult res = Null;
        bool ok = myCommand.parse(args, out res)

        bool foo = r.Options["foo"];
        float bar = r.Options["bar"];
        string[] baz = r.Positionals["baz"];

        Console.WriteLine("foo value: " + foo);
        Console.WriteLine("bar value: " + bar);
        Console.WriteLine("baz value: " + Baz.Join(" "));
    }

    //  Sample Output
    // ParseData.cs "Hey there" "Mr. Grinch" --bar 69 --foo"
    // foo value: true
    // bar value: 69
    // baz value: Hey there Mr. Grinch

### The Workflow

To create custom command parsers, the basic workflow starts with creating a `cgParse.Command`. Then you can create and add any command line options and positional arguments that the command takes, as well as specifying the backing field for each of these arguments and any default values.

After designing your commands, you simply call `cgParse.ParseArgs` and you're good to go.

The three major types are `Command`, `ArgDescriptor`, and `OptionDescriptor`. You can then add arguments via `AddPositional` for positional arguments, `AddOption` for optional arguments, and `AddSubCommand` for adding sub commands.

### cgShell.Command

`Command` is an object with a set of arguments (both positional and optional) as well as a set of subcommands that can be called (similar to how the program `git` has subcommands like `pull` and `push`).

There are four main methods you'll be using from `Command`. These are `AddOption`, `AddPositional`, and `AddSubCommand`.

When designing a command, the first parameter is the string `predicate`, which is the string used to invoke the command (e.g. the program name or the name of the subcommand, like `pull`).

An argument in the general sense is any extra piece of data that gets passed on the command line to the `Command` object's `ParseArgs`. Arguments always have some sort of backing data field, and when `Command` parses an input, it automatically makes sure sure that any arguments passed are well-formed, can be parsed into the destination data type, and that the required number of arguments is met.

After parsing, you can retrieve the parsed results via the `ParseResult`. Each argument always can be referred to by its `LongName` but only `OptionDescriptor` has access to a `ShortName` (which can also be used to refer to it). Optionally, when calling either `AddOption` or `AddPositional` there is an optional second parameter, `refName`, which provides yet another name for accessing the value of the argument after the parse. An argument may be either an "optional" or a "positional". It is important to note that being optional or positional says nothing about the argument being required or not.

Commands keep one set of option definitions and one set of positional definitions. Each item in the set of options requires that each `LongName`, `refName` and `ShortName` is unique among the set, and each argument in the set of positionals must have a unique `LongName` and `refName` among the set of positionals. That said, it is entirely legal to have two arguments with the same `LongName` or `refName`, so long as one is in the set of options, and one is in the set of positionals.

### Positionals

A positional takes no explicit identifier when passed on the command line, and they are instead identified by the order in which they are passed on the command line. This format generally looks like: `<predicate> <postional_one> <positional_two>...`. Positional arguments can take the same data types as optional ones, and share all the same data structurally (with the exception of the `ShortName` property). 

You can add a positional by simply creating a `ArgDescriptor` object and calling the method `Command.AddPositional(ArgDescriptor argDesc)`. The method takes the passed-in cli argument and adds it to the positionals set internally. You can in theory add a `OptionDescriptor` as a positional argument instead, but its `ShortName` will be ignored, and it will be treated as a positional. Each command keeps its two separate sets internally. Again, there is a second, optional `string` parameter called `refName` if you choose to supply one. There is also a convenience version that takes `param ArgDescriptor[]`, if you don't desire a `refName` for any of the supplied `ArgDescriptor`s. 

The order of positionals is determined by the order in which `AddPositional` is called. `AddPositional(arg1, arg2)` results in the command `<predicate> <arg1> <arg2>` while `AddPositional(arg2, arg1)` results in a command of the form `<predicate> <arg2> <arg1>`.

Positionals are considered required if there is no default value supplied to the positional when the object is parsed. It is generally wise to include required positionals before positionals that aren't, for the same reason that C#'s compiler won't let you provide optional parameters before required parameters in functions. That said, we don't enforce any strict rules on this, and you are free to intermix required and non-required positional arguments, just know that intermixing may cause some strange behavior. For example, a command that takes the form `<predicate> <not-required> <required>` will not parse the string `<predicate> foo` because the second positional, which was required, was omitted. In essence, non-required positionals that come before required positionals, become required logically anyway.

Positionals can take all the same backing fields as options can, though there is a limitation on the number of "list" positional arguments that can exist. A list is just an argument where there is no well-defined number of parameters that the argument takes. In other words, with regard to arguments that aren't "well-defined" (see the section on `ArgDescriptor` for a more formal presentation of the term "well-defined"), there may only be one "list" positional argument for a command. Further, this "list" argument must be the last positional argument added.

### Optionals

An option takes the form `--<LongName>` or `-<ShortName>`. Options denote optional data to be supplied. Options can take parameters of their own to store data, like `--<LongName> <value(s)>`. Or, in the case that the backing data is of type boolean, `--<LongName>` or `-<ShortName>`, without any parameters, is sufficient. As of right now, options are exactly that, optional, but there are plans to add support for options that are required, as well as options that are mutually exclusive, and mutually inclusive.

Options that are booleans may also be chained together like `-abcd` if `a`, `b`, `c`, and `d` are all short names of optional arguments and each is of backing type `bool`.

So far, no support exists for `=` or `:` assignment. That is to say, options of the form `--option=value` or `-o=value` or `--option:value` or `-o:value`will fail to be parsed.

You can add options through the use of the `AddOption(OptionDescriptor opt)` command, and optionally supply a `refName` as the second parameter. Again, there is also a convenience method foradding multiple options at once, if you don't supply a `refName` for any of them. That method is `AddOption(param OptionDescriptor[] opts)`. The order of calling `AddOption` is not important, and, in fact, we make no guarentees about the internal ordering of options, or the ordering in which they appear in help text, only that it will be consistent.

Optionals, unlike positional arguments, may have an unlimited number of list arguments, but just because you can, doesn't mean you should. A statement like `<predicate> <positional> --list_one 1 2 3 --list_two 3 2 1` will produce an output with the positional having the value supplied, `list_one` having the values 1-3, and `list_two` having the values 3-1. But a similar command like: `<predicate> --list_one 1 2 3 <positional> --list_two 3 2 1` will fail, because the parse algorithm will assume that the `<positional>` supplied is part of the list argument.

A good alternative for these situations is the `AppendMode` which can be enabled in the constructor of the `OptionDescriptor`. Append mode can help to form lists where the number of arguments is well defined, but append mode arguments can be called multiple times to keep adding to the list. E.g. `<predicate> --list_arg 1 2 3` becomes `<predicate> --list_arg 1 --list_arg 2 --list_arg 3`, which, while more verbose, won't run into the issues that non-well-defined lists might run into.

Finally, `cgShell` does support `--` unix-style syntax. A `--` indicates that every argument following the `--` is positional, regardless of formatting of the arguments. For example, a command of the form `<predicate> -v` indicates to invoke a command with the specified `predicate` and using the option `-v` which takes no arguments. Alternatively, specifying `<predicate> -- -v` specifies that you are invoking a command with the specified `predicate` but you are passing it a *positional* argument with the string value "-v" .

> **NOTE:** All `Command` objects come with a default option added. This option has the long name `help` and the short name `h`. When supplied, it prints the help text and immediately ceases the parsing process, regardless of if the statement was valid or not.

### Subcommands

Subcommands can be add via the `AddSubCommand` method, which takes a `cgParse.Command` parameter. These commands are then nested in a tree-like manner, with the top-level command parsing everything up until the end or until a subcommand is hit (whichever comes first). If a subcommand is parsed before the end, parsing ceases, and all arguments up until that point are processed by the top level command. Then the subcommand begins to parse every argument after itself until it reaches the end or another subcommand, and so on.

For example, invoking `command --option subcommand <positional>` will pass the option `--option` to be parsed by the `Command` object with the `command` predicate. The argument specified by `<positional>` is passed to the `Command` object with the predicate `subcommand`, which was added as a subcommand of the first `Command` object. It is important to realize that, if you intend to utilize subcommands, it is often a good idea to omit positional arguments until the deepest subcommand. In the previous example, if `command` possessed a required positional argument, the above statement would have failed, because the string `subcommand` stopped parsing of the top level command's arguments, thus the top level command was never supplied the required positional argument.

That said, commands and subcommands may have options and postionals with names (`LongName`s, `ShortName`s, or `refName`s) that overlap, and they do not share any of the same arguments. For all intents and purposes they are separate, and are connected by the nesting property of commands and subcommands.

A command may have as many subcommands as it likes, and all subcommands may have a practically infinite number of subcommands themselves, though, in practice, usually only 2 or 3 levels of subcommands end up being utilized.

### ArgDescriptor

ArgDescriptor is the basic class for defining arguments. The basic concepts of cli arg are that it contains some data field that can be set from the command line. This data field can of type `int`, `int[]`, `float`, `float[]`, `string`, `string[]`, or `bool`. `ArgDescriptor` says nothing about whether the argument is positional or optional, it just says that it will store some data. 

When constructing the `ArgDescriptor`, the first option is always the `LongName`. The long name is just what the arg is called, and how it should be referred to as. You can use this long name to retrieve the data after the parse, and if the `ArgDescriptor` ends up being passed to the `AddOption` function, then the `LongName` is also the name that you use to invoke it on the command line (like `--LongName <arg>`).

The second constructor argument is also very important, as it defines what data the argument takes. If you specify a type from the `ArgData.DataType` enum, then you enforce the data type, but say that there is no default value. If you provide instead a default value here, then the type is determined by the type of the default value passed in as the default.

The rest of the constructor parameters are optional parameters you can assign, usually through the use of named arguments.

For single-data arguments (the backing field is not an array type), the only other parameters are:

| Argument Name | Description | Default Value |
| --- | --- | --- |
| helpText | the text displayed in the help message | "" |

For arguments with array-backed data, all of the options of the single-data constructor variants are available plus a few more, which are:

| Argument Name | Description | Default Value |
| --- | --- | --- |
| appendMode   | Whether specifying the data on the command line replaces the default array value, or appends to it | false |
| minArgs      | the minimum number of parameters that the argument takes. -1 Means there is no minimum | -1 |
| maxArgs      | the maximum number of parameters that the argument takes. -1 Means there is no maximum | -1 |

It should be noted here that minimum and maximum args are inclusive. That is to say, the maximum refers to the maximum allowable, and the minimum is the minimum allowable. Setting these to the same value has a significance. It means that the argument is "well defined", which means that there is an exact number of parameters that the argument takes. `ArgDescriptor` objects with a backing data that is a single item (`int`, `float`, `string`, `bool`) are always "well defined".

### OptionDescriptor

The exact same as `ArgDescriptor` except that has one extra property called the `ShortName`. The short name only applies to options, and is a single character that makes it easy to refer to an option. A common example would be the option "verbose". Specifying the long name on the command line looks like `--verbose`, but specifying the short name looks like `-v`. In this case, the letter 'v' is the short name.

The short name is accessible as an optional paramter in all the constructors of `ArgDescriptor` with the name `shortName` and it has a default value of `' '`. The short name is ignored if it is `' ' ` and generates a warning and is ignored if it is not a letter-character.


### ArgData

The class `ArgData` is how we maintain a single interface to all the possible types that could underly a parsed argument, without sacrificing an inordinate amount of memory or complexity to do so. The main item to note in`ArgData` is a property call `Value`. Accessing `ArgData.Value` returns an `object` that boxes the value.

You can simply cast this returned object to the type that you know underlies it. E.g. calling `ArgData data = new ArgData(1f);` generates a arg data object, and its value can be retrieved by calling `float myFloat = (float)data.Value`. That said, there also exists, for convenience, an implicit conversion between `ArgData` and any of hte underlying types of arg data. So if we created our `ArgData data = new ArgData(1f)`, we could actually retrieve the value with a simple `float myFloat = data`. Nifty!

If (for some reason) you DON'T know what type underlies the argument (you generally do, since you probably defined it and added the argument in the same file and only a few lines above), you have the convenience of being able to call a `switch` statement on `ArgData.Type` and determine what to do from there, based on the returned `ArgData.DataType`. Or, you can call `ArgData.SysType` to get the `System.Type` representation of the type, and do something with that as well (Maybe some `Convert.ChangeType()` magic if you feel like it).

Generally you only work with this class when it is returned as part of a `cgParse.ParseResult` after a succesful parse on the command line. Note that `Value` **can** return null if no  default value was provided when constructing the `ArgDescriptor` at the beginning, so null-checks may be wise in situations where no default value is provided for an optional argument. As well, be aware that the implicit conversion from `ArgData` back to your desired data type does *not* protect from bad cast exceptions. The implicit conversion just does an internal cast to save on verbosity. Functionally, `float f = (float)data.Value;` is the exact same as `float f = data;`. 

For positional arguments, we are guarenteed that they have a value of some kind after a parse, so it is not necessary to null-check positional arguments.

### cgParse.ParseResult

The parse result from the command line. This includes all of the data passed into the command line which is accessible via two accessors. `cgParse.ParseResult.Options` is an indexable dictionary that contains the `ArgData` objects for the options, and `cgParse.ParseResult.Positionals` contains all data for the positional arguments. You access these dictionaries through either the `LongName` of the argument, the `ShortName` (if the argument is in the `Options` dictionary), and by the reference name (`refName`) if one was provided when you called `AddOption` or `AddPositional` at the beginning.

As well, if any subcommands were included, you can figure out which subcommand was called through the `SubPredicate` property of `cgParse.ParseResult` (returns the invoked subcommand's predicate), and you can access the parsed data for the subcommand via the property `SubResult`. Not that SubResult is `null` if there was no subcommand supplied.

It is important to realize that the data passed back by the `cgParse.ParseResult` is a *copy* of the default data that you specified when when calling `AddOption` or `AddPositional`. Those two functions and the `ArgDescriptor` objects that you supply to them only define the template by which the command parses input strings.

### cgParse.HelpTextFormatter

That said, you  may also want to supply a `cgParse.HelpTextFormatter` to your commands so that help text is printed prettily. If no formatter is supplied to the `cgParse.Shell` then help text will only be semi-formatted (functional, but somewhat ugly). To create a text formatter, you simply need to create the formatter with one of the two constructors, and set the `cgParse.Command.Formatter` property

If you choose to use the single argument constructor (less likely, for a reason I'll get to in a moment), then you supply a single `int` that is the number of columns in the output window. This also means that the text formatter also assumes that each character takes up exactly one column. As you can imagine, this is almost exclusively useful for *actual* terminals that have a fixed column number and monospaced fonts. Of course, if you are using a monospaced font, and know the number of columsn in your output window, you can probably use this constructor still. 

If you choose the second constructor, you need to provide two things. One is still the `int` that is the number of columns, except "column" here is a much more abstract term. Essentially, "columns" here means the number of "unit-widths" that the output window occupies. This could be pixels, inches, feet, whatever. Then you also need to supply a `System.Func<char, int>` as the second parameter, which takes in a `char` and determines its width in "unit-widths" and returns it as an `int`.