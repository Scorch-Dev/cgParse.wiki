# cgShell

The cgShell is a chaotic-good-aligned developer console that we've developed for Sentinel. This document will get you up and running on how to use cgShell to create commands for debugging and development, and give a high-level overview of some of the core concepts and themes of the library.

cgShell is designed on top of an argument parsing library called cgParse that we also wrote in-house, which was designed with Python's argparse library in mind. The idea is that you should be able to design commands with easily-created and customizable arguments, which are automatically parsed to the destination data-type. Then when the parse is run, the library ensures that the command line arguments are well-formed, and uses your pre-defined command template to parse and user-defined data before.

Using cgShell, commands have a slightly modified structure then in the vanilla argument-parsing library, because they need to be attachable to objects and act like programs into themselves in order to support the feeling of a fully functing terminal in Unity. Each command is design with callback that is automatically called when cgShell detects the command being called. cgShell commands also have the benefit of having hooks to the console GUI and can write output to it.

### Table of Contents

* [Example](#example)
* [Quick Start Guide](#quick-start-guide)
* [Major Concepts and Class Types](#major-concepts-and-class-types)

## Example

Here's a quick example of the power of cgShell's command system to give you an idea. 

    //MyCommand.cs
    public class MyCommand : cgShell.Command {

        //define our predicate and argument template
        public MyCommand() : base("testCommand"){

            OptionDescriptor fooOpt = new OptionDescriptor("foo", ArgData.DataType.Bool, helpText: "Whether or not to foo");
            OptionDescriptor barOpt = new OptionDescriptor("bar", 42f, helpText: "The weight of bar as as a float");
            ArgDescriptor bazPos = new ArgDescriptor("baz", ArgData.DataType.StringArray, minArgs: 1, maxArgs:2)

            AddOption(fooOpt);
            AddOption(barOpt);
            AddPositional(bazPos);
        }

        //define what to do when cgShell invokes our command
        public override void Invoke(cgParse.ParseResult r) {
            bool foo = r.Options["foo"];
            float bar = r.Options["bar"];
            string[] baz = r.Positionals["baz"];

            Write("foo value: " + foo);
            Write("bar value: " + bar);
            Write("baz value: " + Baz.Join(" "));
        }
    }

    //MyShell.cs
    public class MyShell : cgShell.Shell {
        void Start() {
            AddCommand(new MyCommand());

            ProcessCommand("testCommand "Hey there" "Mr. Grinch" --bar 69 --foo");
        }
    }

    //Output:
    foo value: true
    bar value: 69
    baz value: Hey there Mr. Grinch

## Quick Start Guide

### A basic, UnityEvent-driven setup

To get started quickly, you can drag your cgShell prefab into the scene as a direct child of a canvas object. You can also add simple, no-argument commands to the shell by utilizing the `defaultCommands` list in the Unity inspector view of the `Shell` script. Simply add items to the list, give them a predicate (which is used to invoke the command), and an event to fire when that predicate is entered on the console. When the game starts, the shell will populate with your commands, and you can use them! The shell also comes with a built-in `clear` command (clears the display), and an `exit` command (disables the shell).

At this point, you're actually good to go, and, for many, this is probably all the functionality you'll ever need out of cgShell!

If you need something more though, things like adding arguments, options, specific data backing types for these arguments, etc., then keep reading. 

### The Workflow

To create more complex custom commands, the basic workflow starts with deriving `cgShell.Command`. Derived commands should reimplement the constructor (making sure to call the base class constructor). In the reimplemented constructor, you add any command line options and arguments that the command takes, as well as specifying the backing field for each of these arguments. You must then override the `Invoke` method in order to tell the command what to do once it has been called.

After designing your commands, you derive `cgShell.Shell` (which derives `MonoBehaviour` so it can be attached to a game object). In the `Start()` function of `Shell`, you instantiate each of your commands, and then call `AddCommand` to add it to the shell. You finally replace the default `cgShell.Shell` script on your cgShell prefab, and your at a pretty good spot.

### My First cgShell

We're going to walk through an example where we create a custom shell that has one command called "kill". The "kill" command does exactly what it sounds like, it makes the specified character die. Our command will have the option to pass a string argument that dictates what the dying character's last words will be. The kill command also has a required argument, which is the name of the `GameObject` which is to die.

Designing the class and the constructor would look like.

    using cgShell;

    public class KillCommand : cgShell.Command {
        
        public KillCommand() : base("kill") {
            ArgDescriptor toKillArg = new ArgDescriptor("toKillName", ArgData.DataType.String);
            OptionDescriptor lastWordsOpt = new OptionDescriptor("lastWords", "");

            AddPositional(toKillArg);
            AddOption(lastWordsOpt);
        }
    }

In the constructor, note we call the base constructor passing in the string `"kill"`. This string, passed to the base constructor, is the predicate we use to invoke the command (in this case "kill"). We then instantiate our argument descriptor as `ArgDescriptor` and our option descriptor as `OptionDescriptor`. The first parameter is always used to assign the `LongName`, which is the most sure-fire way to refer to an argument on the command line or after a succesful parse. The second parameter is the value that the `ArgDescriptor` takes. This is the default value if a value is specified (like `""`) or a specification on the type it *should* be, as was the case by specifying `ArgData.DataType.String`. If we had provided a default value to `toKillArg`, then it would still be positional (we're calling `AddPositional` on it after all), but it wouldn't be required because it would have a default value to fall back on. In this case, because we didn't provide a default string value to `toKillArg`, it is a required positional argument.

Next, we simply call `AddPositional` to add our positional argument, and `AddOption` to add our optional argument.

We then must worry about implementing the `Invoke` command. `Invoke` is an abstract method that gets called when a succesful parse occurs of the command on the command line. `Invoke` passes us back a `ParseResult` which can be used to access the parsed data.

    public class KillCommand : cgShell.Command {

        //ctor...
        //...

        public override void Invoke(cgParse.ParseResult result) {
            GameObject toKill = GameObject.Find( result.Positionals["toKillName"] );
            if(toKill == null) {
                Write("Oh no, that's not a real game object!");
                return;
            }

            string lastWords = result.Options["lastWords"];
            if(lastWords != "")
                Write(lastWords);

            GameObject.Destroy(toKill);
        }
    }

Some highlights of this function are that we can grab arguments from the parse by simply accessing `result.Positionals` or `result.Options`and indexing it. The indexer we used to access the value, you might have realized, is the *same* string that we passed to the constructors of `ArgDescriptor` and `OptionDescriptor`. The returned value from these dictionaries is actually of type `ArgData`, but, in this case, we allowed the implicit conversion from `ArgData` to `string` to allow us to pass `result.Positionals["toKillName"]` directly to `GameObject.Find`. Similarly an implicit conversion was used to convert the `result.Options["lastWords"]` to the `string`.

Also note that we make two calls to `Write()`. The `Write()` method is a special method that hooks straight into our `cgShell.ShellDisplay` and writes to the console, so we don't have to break gameplay to check our `Debug.Log` or anything like that. The `Write` function won't append any extra characters explicitly, but because of limitations of Unity, each message has to show up as its own game object in the console output, so, visually, it appears as if a `\n` character is appended to the string on `Write`.

It's worth noting as well though, that, while conversion exist to implicitly convert from `ArgData` back to our primitive type, if you don't provide a default value to `OptionDescriptor`, the underlying `ArgData` may not have any data stored in it after the parse. If this is the case, it may be useful to first call `ArgData.HasValue` before assigning retrieving the data itself, as you may get null reference or bad cast exceptions in this case. In this example, we provided a default value to `OptionDescriptor`, so we didn't have to worry about it.


Finally We create our `cgShell.Shell` object. This part is simple.

    public class MyShell : cgShell.Shell {
        
        void Start() {
            KillCommand killCmd = new KillCommand;
            AddCommand(killCmd);
        }
    }

As you can see, in `Start`, we simply instantiate our command template, then we add it using `AddCommand`.

We then replace the default `cgShell.Shell` script with our MyShell script in the inspector for the cgShell prefab. Now we can boot up our game, go into play mode, and type `Kill Bob --lastWords "I don't want to die!"`, which will kill the game object `Bob` and print "I don't want to die!" to our shell console! We could have just as easily omitted the option though and simply typed `Kill Bob` and Bob would have died stoicly without his pitiful last words being printed to the console.

## Major Concepts and Class Types 

### cgShell.Command

`Command` is an object with a set of arguments (both positional and optional) as well as a set of subcommands that can be called (similar to how the program `git` has subcommands like `pull` and `push`).

There are four main methods you'll be using from `Command`. These are `AddOption`, `AddPositional` `AddSubCommand` and `Invoke`.

When designing a command, the first parameter in the base class constructor is the string `prediate`, which is the string used to invoke the command from the console. Working in combination with the predicate is the `Invoke` function, which must be overridden when deriving `cgShell.Command`. This way, when the predicate is typed on the command line, the function `Invoke` is called. You can pass extra information to `Invoke` in the form of arguments.

An argument in the general sense is any extra piece of data that gets passed on the command line to the `Command` object's `Invoke` function. Arguments always have some sort of backing data field, and when `Command` parses an input, it automatically makes sure sure that any arguments passed are well-formed, can be parsed into the destination data type, and that the required number of arguments is present. Each argument always can be referred to by its `LongName` but only `OptionDescriptor` has access to a `ShortName` (which can also be used to refer to it). Optionally, when calling either `AddOption` or `AddPositional` there is an optional second parameter, `refName`, which provides yet another name for accessing the value of the argument after the parse. An argument may be either an "optional" or a "positional". It is important to note that being optional or positional says nothing about the argument being required or not.

Commands keep one set of option definitions and one set of positional definitions. Each item in the set of options requires that each `LongName`, `refName` and `ShortName` is unique among the set, and each argument in the set of positionals must have a unique `LongName` and `refName` among the set of positionals. That said, it is entirely legal to have two arguments with the same `LongName` or `refName`, so long as one is in the set of options, and one is in the set of positionals.

> NOTE: `cgShell.Command` actually *derives* from the original object defined in `cgParse.Command`. Be sure to use the proper namespace when instantiating these, or you'll run into some headaches.

### Positionals

A positional takes no explicit identifier when passed on the command line, and they are instead identified by the order in which they are passed on the command line. This format generally looks like: `<predicate> <postional_one> <positional_two>...`. Positional arguments can take the same data types as optionals, and share all the same data structurally (with the exception of the `ShortName` property). 

You can add a positional by simply creating a `ArgDescriptor` object and calling the method `Command.AddPositional(ArgDescriptor argDesc)`. The method takes the passed-in cli argument and adds it to the positionals set internally. You can in theory add a `OptionDescriptor` as a positional argument instead, but its `ShortName` will be ignored, and it will be treated as a positional. Each command keeps its two separate sets internally. Again, there is a second, optional `string` parameter called `refName` if you choose to supply one. There is also a convenience version that takes `param ArgDescriptor[]`, if you don't desire a `refName` for any of the supplied `ArgDescriptor`s. 

The order of positionals is determined by the order in which `AddPositional` is called. `AddPositional(arg1, arg2)` results in the command `<predicate> <arg1> <arg2>` while `AddPositional(arg2, arg1)` results in a command of the form `<predicate> <arg2> <arg1>`.

Positionals are considered required if there is no default value supplied to the positional when the object is parsed. It is generally wise to include required positionals before positionals that aren't, for the same reason that C#'s compiler won't let you provide optional parameters before required parameters in functions. That said, we don't enforce any strict rules on this, and you are free to intermix required and non-required positioanl arguments, just know that intermixing may cause some strange behavior. For example, a command that takes the form `<predicate> <not-required> <required>` will not parse the string `<predicate> foo` because the second positional, which was required, was omitted. In essence, non-required positionals that come before required positionals, become required logically anyway.

Positionals can take all the same backing fields as options can, though there is a limitation on the number of "list" positional arguments that can exist. A list is just an argument where there is no well-defined number of parameters that the argument takes. In other words, with regard to arguments that aren't "well-defined" (see the section on `ArgDescriptor` for a more formal presentation of the term "well-defined"), there may only be one "list" positional argument for a command. Further, this "list" argument must be the last positional argument added.

### Optionals

An option takes the form `--<LongName>` or `-<ShortName>`. Options denote optional data to be supplied. Options can take parameters of their own to store data, like `--<LongName> <value(s)>`. Or, in the case that the backing data is of type boolean, `--<LongName>` or `-<ShortName>`, without any parameters, is sufficient. As of right now, options are exactly that, optional, but there are plans to add support for options that are required, as well as options that are mutually exclusive, and mutually inclusive.

Options that are booleans may also be chained together like `-abcd` if `a`, `b`, `c`, and `d` are all short names of optional arguments and each is of backing type `bool`.

So far, no support exists for `=` or `:` assignment. That is to say, options of the form `--option=value` or `-o=value` or `--option:value` or `-o:value`will fail to be parsed.

You can add options through the use of the `AddOption(OptionDescriptor opt)` command, and optionally supply a `refName` as the second parameter. Again, there is also a convenience method foradding multiple options at once, if you don't supply a `refName` for any of them. That method is `AddOption(param OptionDescriptor[] opts)`. The order of calling `AddOption` is not important, and, in fact, we make no guarentees about the internal ordering of options, or the ordering in which they appear in help text, only that it will be consistent.

Optionals, unlike positional arguments, may have an unlimited number of list arguments, but just because you can, doesn't mean you should. A statement like `<predicate> <positional> --list_one 1 2 3 --list_two 3 2 1` will produce an output where with positional having the value supplied, `list_one` having the values 0-3, and `list_two` having the values 3-0. But a similar command like: `<predicate> --list_one 1 2 3 <positional> --list_two 3 2 1` will fail, because the parse algorithm will assume that the `<positional>` supplied is part of the list argument.

A good alternative for these situations is the `AppendMode` which can be enabled in the constructor of the `OptionDescriptor`. Append mode can help to form lists where the number of arguments is well defined, but append mode arguments can be called multiple times to keep adding to the list. E.g. `<predicate> --list_arg 1 2 3` becomes `<predicate> --list_arg 1 --list_arg 2 --list_arg 3`, which, while more verbose, won't run into the issues that non-well-defined lists might run into.

Finally, `cgShell` does support `--` unix-style syntax. A `--` indicates that every argument following the `--` is positional, regardless or formatting of the arguments. For example, a command of the form `<predicate> -v` indicates to invoke a command with the specified `predicate` and using the option `-v` which takes no arguments. Alternatively, specifying `<predicate> -- -v` specifies that you are invoking a command with the specified `predicate` but you are passing it a *positional* argument with the string value "-v" .

> **NOTE:** All `Command` objects come with a default option added. This option has the long name `help` and the short name `h`. When supplied, it prints the help text and immediately ceases the parsing process, regardless of if the statement was valid or not.

### Subcommands

Subcommands can be add via the `AddSubCommand` method, which takes a `cgShell.Command` parameter. These commands are then nested in a tree-like manner, with the top-level command parsing everything up until the end or until a subcommand is hit (whichever comes first). If a subcommand is parsed before the end, parsing ceases, and all arguments up until that point are processed by the top level command. Then the subcommand begins to parse every argument after itself until it reaches the end or another subcommand, and so on.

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

### cgShell.Shell

This is the data layer of the shell. It is an abstract class that derives from Unity's monobehavior, and can thus be attached to any game object in the scene. It's job is to parse args only. In order to design your own shell with its own commands, simply create a class deriving from cgShell.Shell, and, in the start method, instantiate all of your commands and call `AddCommand()`. You can also programatically remove commands via `RemoveCommand()` if that's something you ever need to do.

This class also comes with an inspector assignable field called `defaultCommands`, which is a list. Each list element has a field `predicate` and a field `onInvoke`. At the start of the game, any items in this list are populated into the shell immediately, and can be called simply by calling the `predicate` in the shell, and the `OnInvoke` event will fire for that predicate. This is a quick way to prototype certain functionalities that don't require complex arguments or a lot of time to build. Simply write the test command, drag and drop it into the event inspector, and you're good to go.

### cgShell.ShellDisplay

This is the presentation layer of our shell, and behaves and looks much like your standard Unix terminal. It is generally not meant to be derived, but I'll mention it for the sake of completeness. It handles the presentation layer, and passing arguments from the GUI to the underlying shell object. We provide this class separately so that you can derive `cgShell.Shell` without reimplementing the display. Alternately, you can reimplement/replace the display all on your own, and still have it be compatable with any `cgShell.Shell`. That said, redesigning the shell display isn't the quickest or easiest task on earth, and the `ShellDisplay` we've included should be more than good enough to cover the majority of use cases. 

It requires another component of type `cgShell.Shell` be placed on the same object for it to work. Though, you can also just drag and drop the prefab in the scene and not worry about setting it up yourself.

#### Reimplementing ShellDisplay (not recommended)

If, however, you really want to reimplement the display entirely, you'll need to do a few things. To parse a command, you only need to be aware of the method `cgShell.Shell.ProcessCommand(string commandString)`. This command is how you interface with the underlying shell. All your display needs to worry about is how to acquire command strings from the user, and how to write back to the user. As well, you need to make sure to subscribe to the `cgShellShell.onWrite` event. `onWrite` is fired by the shell whenever a command tries to write to the console. The handler is a delegate that returns `void` and takes a single `string`. You can subscribe to it easily enough by using `shell.onWrite += MyWriteToConsoleMethod`. The rest of your display is up to you to decide, and this is the bare minimum for reimplementing the display.

That said, you  may also want to supply a `cgParse.HelpTextFormatter` object so that help text is printed prettily. If no formatter is supplied to the `cgShell.Shell` then help text will only be semi-formatted (functional, but somewhat ugly). To create a text formatter, you simply need to create the formatter with one of the two constructors, and call `cgShell.Shell.SetFormatter(cgParse.TextFormatter formatter)` on your formatter. The text formatter constructor you choose matters a great deal. 

If you choose to use the single argument constructor (less likely, for a reason I'll get to in a moment), then you supply a single `int` that is the number of columns in the output window. This also means that the text formatter also assumes that each character takes up exactly one column. As you can imagine, this is almost exclusively useful for *actual* terminals that have a fixed column number and monospaced fonts. Of course, if you are using a monospaced font, and know the number of columsn in your output window, you can probably use this constructor still. 

If you choose the second constructor, (you will most likely do so in Unity), you need to provide two things. One is still the `int` that is the number of columns, except "column" here is a much more abstract term. Essentially, "columns" here means the number of "unit-widths" that the output window occupies. This could be pixels, inches, feet, whatever. Then you also need to supply a `System.Func<char, int>` as the second parameter, which takes in a `char` and determines its width in "unit-widths" and returns it as an `int`.

You can then call `SetFormatter` on your formatter and you should be good to go. It should be noted that whenever you resize your display window, you will need to create a new formatter and supply it. Alternatively you can update the one you supplied earlier, as it is passed as a reference anyway.

One hazard you may run into in Unity is that fonts are loaded "dynamically" by default, so attempting to get the width of a character is often difficult, as the information is not always available. Essentially, Unity only caches character widht information of a font, *after* that letter of that font has been rendered at least once to a texture. At the start of a run, this can be problematic as little text has been printed yet, and, as a consequence, little information about the font has been cached, so reliably retrieving characters widths can be hard.

A few hacks exist to work around this, (see the function `HackTheSystem()` in the file `ShellDisplay.cs` for an example, it's pretty convoluted). Alternatively, you can change the import setting on the font you use to "Unicode" mode, and the character information is available up front in exchange for a small performance hit up front when the game first loads. Though, setting the import mode to "Unicode" often comes with its own set of issues, as then scaling the font might not lead to information being available again. Moral of the story, getting character widths from a font is really not something Unity devs considered when creating the framework and API for game developers.

