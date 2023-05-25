## General list syntax

Lists are often used through out the program. The syntax is the same each time: `[4,4,4,4]`  
Comma separated numbers enclosed on both sides with brackets.  
**Apart from the `list` command every given list has to be one dimensional** - so just a simple array.

Lists or arrays are a essential part of JNetVisualFX! Good thing its pretty straight forwars on how to use them:  

You can quickly print a list by using the `$` operator and the list name: `$input`in the command line.  
This will print the list.

### Creating your own arrays
To create a new list use: `list <listname> <[array]>` - `list input [4,5,6]`
The name is a essential part as this is how the list is stored and retrieve later on.
With this command you can create one- and two-dimensional lists.  

**One-Dimensional**:      
`[<num>,<num>]` - `[20,20,3,4]`  
  
**Two-Dimensional**:
`[[<num>,<num>],[<num>,<num>]]` - `[[1,0],[0,1],[1,1],[0,0]]`

**Note that you can also emit the `,` between arrays in the two-dimensional declaration like this: `[[1,0][0,1][1,1][0,0]]`


#### Retrieving and updating a list  

Created lists are automatically stored under the given name. To update a list use the same `list` command with the same name:
`list input [6,5,4]`

To quickly edit created lists use:  
 `listget <listname>`  
This will place the correct update command in your command line, all you need to do it edit the array and press `ENTER`.

