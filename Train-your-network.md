**All commands related to network functions have the prefix `jnet_`**  
After you know how to create and handle lists and create a Network it comes to training it.  


### Default training

Per default the training is slowed down a lot to see the model in action.  
This can be changed using `set trainDelay <value in millisecond>` (64 default)  


To train you network you simply call `jnet_train(<input-list>,<output-list>, <repetitions>)` 
So `jnet_train(input,output, 10)` if you previously configured both a input and output list.
<br>  
**Note that you dont use the `$`-operator as only lists are accepted here!**  
**The input and output lists have to be of the same length and also match the network input- and output-size respectively!**   

So if the network has size `[2,2,1]` there are 2 possible combinations:  
**1 training pair per list:**  
input: `[x,x]`  
output: `[x]`   
**multiple pairs:**  
input: `[[x,x],[x,x]]`  
output: `[[x],[x]]`  
<br>
Once a training is running you cant start another one. Use `jnet_fastforward` to quickly finish the training.  
Just look at the visual model to see the size of the first and last layer.  
`<repetition>` values above 50,000 can take a few seconds and most problems dont require more than 1000.


Each repetition you will see the average error calculated after the loss function in the log.

### Graphical Output

The network is drawn as circles for the neurons and the weights connecting them as lines.   
In the forward pass the lines are **RED**.  
In the backpropagation the lines will be **BLUE**.   