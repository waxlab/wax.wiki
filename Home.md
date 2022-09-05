# wax - Wax Lua package core functionalities

## Wax limits global variables.

When the wax module is required, the global table `_G` is set to read-only.

## Functions

local wax = require "wax"
## wax.user
Module with user information



###### `wax.user.id( [username: string] ) : number | nil`
Obtains the user id specified by the `username` argument.
If called without arguments, retrieves the current system user id.


###### `wax.user.name( [userid: number] ) : string | nil`
Obtains the name of the user specified the `userid` argument
If called without arguments, retrieves the current system user id.


###### `wax.user.home( [user: number|string] ) : string | nil`
Obtains the user home directory.
If called with user argument of type number, retrieves by user id.


###### `wax.user.shell( [user: number|string] ) : string`
Obtains the user shell binary path.
If called with user argument of type number, retrieves by user id.


###### `wax.user.groups( [user: number|string] ) : { number, }`
Obtains the list of the groups the the user belongs to.
If called with user argument of type number, retrieves by user id.
# wax.path
This module contains filesystem related functions to list,
retrieve info of files as well as filename handling helpers

## Constants




###### `wax.path.dirsep : string`
Directory separator, that can change accordingly to the system.
* BSD, Linux etc.: `"/"` (slash)

## Path handling




###### `wax.path.real( path: string ) : string | (nil, string)`
Resolves the realpath of the `path` and returns true.
When not possible, returns false and a descriptive string.


###### `wax.path.dirname(path: string) : string`
Get the dir part of the path and return it.
  assert( path.dirname("/usr/lib") == "/usr" )


###### `wax.path.basename(path: string) : string`
Get the dir part of the path and return it.
  assert( path.basename("/usr/lib") == "lib" )


###### `wax.path.build(dir1 ... dirN: string) : string`
Receives a varible number of strings and builds a path from it



###### `wax.path.stat(path: string) : table | (nil, string)`
Get information about path status



###### `wax.path.utime(path: string, atime, mtime: number) : boolean [, string]`
Change file access and/or modification times.



###### `wax.path.access(path: string, mode: string|integer) : boolean [,string]`
Checks if user is allowed to access a file in specific modes.
Returns true if user has acess. Or false and a descriptive 


###### `wax.path.getmod(path: string) : string | (nil, string)`
Returns the integer representation of the mode or nil and an error string
To understand the octal representation of mode, see the use of


###### `wax.path.chmod(path: string, mode: string]) : boolean [, string]`
Works as the system chmod. The number passed to mode should be
an integer number prefixed with "0" to constitute a octal representation


###### `wax.path.chown(path: string, user: string|int): boolean | (nil, string)`
Change path ownership. Group is optional.
  local testuser = "testuser"

## Directory handling




###### `wax.path.getcwd() : string | (nil, string)`
Get the current working directory path.
When not possible, returns nil and a descriptive string


###### `wax.path.isdir(path: string) : boolean [, string]`
If path is directory returns true or returns false with error string
  -- When path exists and is a file


###### `wax.path.exists(path: string) : boolean`
Checks if path exists and returns true or returns false with error string
  assert(path.exists("/") == true)


###### `wax.path.umask([mask: string]) : string`
Set a new mask and returns the old one.
When called without argument, returns the current umask.


###### `wax.path.chdir(path: string) : boolean [, string]`
Changes current working dir.
returns true on success or false and descriptive string


###### `wax.path.mkdir(path: string) : boolean [, string]`
Create a new directory and returns true or returns false with error string.
If you need to create nested subdirectories see `wax.path.mkdirs()`


###### `wax.path.mkdirs(path: string) : boolean [, string]`
Make all missing directories in path string and returns true.
When not possible, returns a descriptive string.ocal ds = "%s"..path.dirsep.."%s"


###### `wax.path.rmdir(path: string) : boolean [, string]`
Remove directory if it is not empty.
  local dirParent = path.build( path.getcwd(), "rmdirParent" )


###### `wax.path.list(directory: string) : iterator, userdata`
Open an iterator to list for filesystem entries inside
the specified directory.


###### `wax.path.listex(pathexp: string) : function, userdata`
List for filesystem entries using word expansions
The usage is very similar of shell `ls` command.

## Symbolic links handling




###### `wax.path.islink(path: string) : boolean`
checks if the path exists and is a link
  assert(path.islink("/somelink") == true)


###### `wax.path.makeLink(orig, dest: string) : boolean [, string]`
Creates a new link from `orig` to `dest` and return true.
When not possible returns false and a descriptive string.


###### `wax.path.linkStat(path: string) : table | (nil, string)`
Get the stat for links returning a table.
When not possible, returns nil and a descriptive string.

## Regular files handling




###### `wax.path.isfile(path: string) : boolean`
Check if path is a regular file and is reachable.
Note that "reachable" doen't means "writable".


###### `wax.path.unlink(path: string) : boolean [, string]`
Removes a file or link and returns true.
When it is not possible, returns false and a descriptive string.

## Named pipes handling

Named pipes or FIFO's are special files used for comunications between


###### `wax.path.ispipe(path: string) : boolean`
Check if the file is a pipe (FIFO)
  assert(path.ispipe("/pipe"))


###### `wax.path.makePipe(path: string) : boolean [, string]`
Create a new named pipe file (FIFO) and return true.
When not possible returns false and a descriptive string.

## Others




###### `wax.path.ischardev(path: string) : boolean`
Checks if the file is a character device.
These are special files used to send data for devices like


###### `wax.path.isblockdev(path: string) : boolean`
Checks if the file is a block device.
These are special files used to manage physical data storage
# wax.template - Simple Lua embedded strings

do
## Basic usage
Suppose you have the following code:


## Lua as template
Sometimes you may prefer to think in terms of "text processing" instead of
string concatenation. This template module allows you to use the Lua

## Backfilters
When using templates is easy to be trapped into distortions due to some kind
of identation, or incur ugly strategies to make text correct aligned.

## Using files as templates
There are many benefits, as your project grows, of having your templates
in separated files.

## Advanced usage

There is specific scenarios where you want to reuse the same template with

### Observations
* Once you load a template, you can have multiple calls with it.
* You can write your own transformation functions inside the template,

## Scoping

Template is sandboxed. It can't see the outer environment neither change it

## Reference

### Module functions
do

###### `template.format(t: string, data: any) : string`
Uses the string `t` as  template to apply the values contained in `data`.
Only the default `wax.template` subset of Lua functions are allowed.


###### `template.load(tplstr: string) : WaxTemplate`
Create a `WaxTemplate` instance from the `tplstr` string argument.



###### `template.loadfile(filename: string): WaxTemplate`
templatefile = require 'wax.path'.getcwd()..'/etc/example/template.lua'
Create a `WaxTemplate` instance from the string contents of `filename`.

### Class `WaxTemplate`




###### `WaxTemplate:assign(module: table)`
Takes the keys of the table parameter and adds to the environment with the
respective values. These values can be used accross template calls under the


###### `WaxTemplate:assign(name: string, value:)`
Assigns a `value` to the template environment `name` accross calls.
local tpl = template.load[[This is {{what}} {{data}}]]


###### `WaxTemplate(data: string) : string`
Apply the data values on template represented by the WaxTemplate instance,
and fetches the resulting string. See above examples for `template.load`
# wax.arg - Argument parsing tools

Different from the C `getopt()` or the GNU convention, `wax.getopt` looks

## The result table
The return of parsing functions is a table. Consider the below example
where the R is the resulting table of a parse:


###### `wax.arg.parse( [arg: list [, pos: number] ] ): table`
parses the argument list and returns a table as in "result table" described
above.
