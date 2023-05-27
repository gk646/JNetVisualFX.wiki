## How to get started:

Upon starting, you won't have a built network yet. For building your first Network you need a NetBuilder, which is a reusable building block for your network.  

### NetBuilder  
One of the most essential commands for creating a network is: `new NetBuilder(<[array]>,<activationFunction>)`    
This creates a NetBuilder, a reusable instance you can - in contrast to the Network - change anytime.     
The list argument has to have brackets: "`[]`". Numbers are separated by commas: "`,`".   

Also accepts a saved list as first argument with `$<listname>`. Will automatically use the first row of a two-dimensional array.  
For more information look at [the page about lists.](https://github.com/gk646/JNetVisualFX/wiki/Working-with-data#creating-your-own-arrays)

For a list of activation functions type `man ActivationFunction` - yes you can autocomplete that.Can be both lower and upper case. 

Note that you can only specify those two arguments. All other customizable variables have to be changed later on and will be initialized to default values:  
- Loss Function: Mean Loss
- Initial weights: Random value between `-0.2f, 0.2f`
- Initial neuron bias: Random value between `-0.2f, 0.2f`
- Learn rate: 0.5
- Momentum: 0.5
- Activation function of the last layer: Linear 

To learn more about customizing your network head to [How-to-customize-your-Network!](https://github.com/gk646/JNetVisualFX/wiki/Customize-your-Network)


### Network

**After** you create your NetBuilder you can call: `new Network`.
This will create a new Network out of the active NetBuilder and will **replace** the old one. 
Thats really all there is to it.
