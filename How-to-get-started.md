### Install

**Windows**  
The application comes already prepackaged in a .zip-archive with a runtime included. Just unzip it and start `JNetVisualFX.exe`.  

**Unix**  
Downlaod the v.x.x.x-LINUX.jar and run it. **You will need a basic Java Runtime installed**.  

### How to get started:

Upon starting, you won't have a built network yet. For building your first Network you need a NetBuilder, which is a reusable building block for your network.    
One of the most essential commands for creating a network is: `new NetBuilder(<[array]>,<activationFunction>)`  
This creates a NetBuilder, a reusable instance you can - in contrast to the Network - change anytime.   
The list argument has to have brackets: "[]". Numbers are separated by commas: ",". 
For more information look at [the page about lists.](https://github.com/gk646/JNetVisualFX/wiki/Working-with-data#creating-your-own-arrays)

For a list of activation functions type `man activationFunction` - yes you can autocomplete that.Can be both lower and upper case. 

Note that you can only specify those two arguments 
, the first argument being a list of numbers representing the neuronCount each layer. Second is a activationFunction.
You can customize your NetBuilder with further commands to your liking.  
When you have your desired NetBuilder call `new Network` to create a new Network with your NetBuilder.  
Voilà, you made your first Network now you can play around with it!

### Terminal

The terminal is the central part of JNetVisualFX allowing you to get information, customize the application and interact with networks.  
It supports:
- Adding and deleting characters
- Scrolling through past commands using UP and DOWN (if there's no autocompletion)
- changing cursor position with LEFT and RIGHT  
- Code completion with TAB (if there's only 1 suggestion)

There's lot of useful commands but these here will get you started:
- `help` - displays helpful information 
- `helpall` - lists all commands in the log
- `man` - used as prefix for methods to display their manual page e.g. `man print`

Feel free to experiment around there's a lot of small commands to explore.


### Working with data
...


### Training your Network
...


### Excercises
[Get started with your first exercise!](https://github.com/gk646/JNetVisualFX/wiki/Exercises)


##
