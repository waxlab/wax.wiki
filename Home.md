# wax - Wax Lua package core functionalities

## Wax limits global variables.


## Functions



###### wax.similar

`wax.similar( t1: any, t2: any )`

Checks if t1 and t2 have similar contents.
## wax.user
Module with user information


###### wax.user.id

`wax.user.id( [username: string] ) : number | nil`

Obtains the user id specified by the `username` argument.


###### wax.user.name

`wax.user.name( [userid: number] ) : string | nil`

Obtains the name of the user specified the `userid` argument


###### wax.user.home

`wax.user.home( [user: number|string] ) : string | nil`

Obtains the user home directory.


###### wax.user.shell

`wax.user.shell( [user: number|string] ) : string`

Obtains the user shell binary path.


###### wax.user.groups

`wax.user.groups( [user: number|string] ) : { number, }`

Obtains the list of the groups the the user belongs to.
# wax.path
This module contains filesystem related functions to list,

## Constants



###### wax.path.dirsep : string

`wax.path.dirsep : string`

Directory separator, that can change accordingly to the system.

## Path handling



###### wax.path.real

`wax.path.real( path: string ) : string | (nil, string)`

Resolves the realpath of the `path` and returns true.


###### wax.path.dirname

`wax.path.dirname(path: string) : string`

Get the dir part of the path and return it.


###### wax.path.basename

`wax.path.basename(path: string) : string`

Get the dir part of the path and return it.


###### wax.path.build

`wax.path.build(dir1 ... dirN: string) : string`

Receives a varible number of strings and builds a path from it


###### wax.path.stat

`wax.path.stat(path: string) : table | (nil, string)`

Get information about path status


###### wax.path.utime

`wax.path.utime(path: string, atime, mtime: number) : boolean [, string]`

Change file access and/or modification times.


###### wax.path.access

`wax.path.access(path: string, mode: string|integer) : boolean [,string]`

Checks if user is allowed to access a file in specific modes.


###### wax.path.getmod

`wax.path.getmod(path: string) : string | (nil, string)`

Returns the integer representation of the mode or nil and an error string


###### wax.path.chmod

`wax.path.chmod(path: string, mode: string]) : boolean [, string]`

Works as the system chmod. The number passed to mode should be


###### wax.path.chown

`wax.path.chown(path: string, user: string|int): boolean | (nil, string)`

Change path ownership. Group is optional.

## Directory handling



###### wax.path.getcwd

`wax.path.getcwd() : string | (nil, string)`

Get the current working directory path.


###### wax.path.isdir

`wax.path.isdir(path: string) : boolean [, string]`

If path is directory returns true or returns false with error string


###### wax.path.exists

`wax.path.exists(path: string) : boolean`

Checks if path exists and returns true or returns false with error string


###### wax.path.umask

`wax.path.umask([mask: string]) : string`

Set a new mask and returns the old one.


###### wax.path.chdir

`wax.path.chdir(path: string) : boolean [, string]`

Changes current working dir.


###### wax.path.mkdir

`wax.path.mkdir(path: string) : boolean [, string]`

Create a new directory and returns true or returns false with error string.


###### wax.path.mkdirs

`wax.path.mkdirs(path: string) : boolean [, string]`

Make all missing directories in path string and returns true.


###### wax.path.rmdir

`wax.path.rmdir(path: string) : boolean [, string]`

Remove directory if it is not empty.


###### wax.path.list

`wax.path.list(directory: string) : iterator, userdata`

Open an iterator to list for filesystem entries inside


###### wax.path.listex

`wax.path.listex(pathexp: string) : function, userdata`

List for filesystem entries using word expansions

## Symbolic links handling



###### wax.path.islink

`wax.path.islink(path: string) : boolean`

checks if the path exists and is a link


###### wax.path.makeLink

`wax.path.makeLink(orig, dest: string) : boolean [, string]`

Creates a new link from `orig` to `dest` and return true.


###### wax.path.linkStat

`wax.path.linkStat(path: string) : table | (nil, string)`

Get the stat for links returning a table.

## Regular files handling



###### wax.path.isfile

`wax.path.isfile(path: string) : boolean`

Check if path is a regular file and is reachable.


###### wax.path.unlink

`wax.path.unlink(path: string) : boolean [, string]`

Removes a file or link and returns true.

## Named pipes handling



###### wax.path.ispipe

`wax.path.ispipe(path: string) : boolean`

Check if the file is a pipe (FIFO)


###### wax.path.makePipe

`wax.path.makePipe(path: string) : boolean [, string]`

Create a new named pipe file (FIFO) and return true.

## Others



###### wax.path.ischardev

`wax.path.ischardev(path: string) : boolean`

Checks if the file is a character device.


###### wax.path.isblockdev

`wax.path.isblockdev(path: string) : boolean`

Checks if the file is a block device.
# wax.template - Simple Lua embedded strings


## Basic usage
Suppose you have the following code:

## Lua as template
Sometimes you may prefer to think in terms of "text processing" instead of

## Backfilters
When using templates is easy to be trapped into distortions due to some kind

## Using files as templates
There are many benefits, as your project grows, of having your templates

## Advanced usage


### Observations
* Once you load a template, you can have multiple calls with it.

## Scoping


## Reference

### Module functions
do

###### template.format

`template.format(t: string, data: any) : string`

Uses the string `t` as  template to apply the values contained in `data`.


###### template.load

`template.load(tplstr: string) : WaxTemplate`

Create a `WaxTemplate` instance from the `tplstr` string argument.


###### template.loadfile

`template.loadfile(filename: string): WaxTemplate`

templatefile = require 'wax.path'.getcwd()..'/etc/example/template.lua'

### Class `WaxTemplate`



###### WaxTemplate:assign

`WaxTemplate:assign(module: table)`

Takes the keys of the table parameter and adds to the environment with the


###### WaxTemplate:assign

`WaxTemplate:assign(name: string, value:)`

Assigns a `value` to the template environment `name` accross calls.


###### WaxTemplate

`WaxTemplate(data: string) : string`

Apply the data values on template represented by the WaxTemplate instance,
# wax.arg - Argument parsing tools


## The result table
The return of parsing functions is a table. Consider the below example


###### wax.arg.parse

`wax.arg.parse( [arg: list [, pos: number] ] ): table`

parses the argument list and returns a table as in "result table" described
