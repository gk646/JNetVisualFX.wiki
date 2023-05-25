## General list syntax

Lists are often used through out the program. The syntax is the same each time: `[4,4,4,4]`  
Comma separated numbers enclosed on both sides with brackets.  
**Apart from the `list` command every given list has to be one dimensional** - so just a simple array.

Lists or arrays are a essential part of JNetVisualFX! Good thing its pretty straight forwars on how to use them:  

### Creating your own arrays
To create a new list use: `list <listname> <[array]>`.  
The name is a essential part as this is how the list is stored and retrieve later on.
With this command you can create one- and two-dimensional lists.  

**One-Dimensional**:      
`[<num>,<num>]` - `[20,20,3,4]`  
  
**Two-Dimensional**:
`[[<num>,<num>],[<num>,<num>]]` - `[[1,0],[0,1],[1,1],[0,0]]`

**Note that you can also emit the `,` between arrays in the two-dimensional declaration like this: `[[1,0][0,1][1,1][0,0]]`


#### Retrieving and updating a list  

In JNetVisualFX you can easily create your own data arrays with a name and they will automaticall be stored for you.
To create your first array use the command: `list <name> <array declaration>`.
This will store the given list under that name. If there are any errors during creating you will see that in the Log and terminal as error.

To retrieve it simple use `$<list-name>`.
