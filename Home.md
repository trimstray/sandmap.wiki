### Welcome to the Sandmap wiki! 

You can [file an issue](https://github.com/trimstray/sandmap/issues) about it and ask that it be added.

---

**[Sandmap](https://github.com/trimstray/sandmap)** is a tool supporting network and system reconnaissance using the massive **Nmap engine**. It provides a user-friendly interface, automates and speeds up scanning and allows you to easily use many advanced scanning techniques.

### Key Features

- simple **CLI** with the ability to run pure **Nmap engine**
- predefined scans included in the **modules**
- support **Nmap Scripting Engine** (NSE)
- **TOR** support (with proxychains)
- multiple scans at one time
- at this point: **7** modules with **174** scan profiles

## command interpreter (cli)

Sandmap provides simple and intuitive cli that supports the entire reconnaissance process using the built-in Nmap options.

Cli consists of two levels:
- `cli(main)>` - the main level by means of which we can set and display session parameters, display information about modules, obtain a list of profiles in a given module, enable a given module and manipulate a temporary command stack.
- `cli(module_name)>` - level of the module that provides many commands available in the main menu. The main differences are the ability to run scan profiles and add them to the temporary stack of commands, as well as displaying the description of each profile.
