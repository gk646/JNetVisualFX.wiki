#### Use custom lists to train your network

To train you network you simply call `train(<input-name>,<output-name>, <repetitions>)`  
_Note that both `<input-name>` and the listget syntax `$<list-name>` can be used here for simplicity sake.
`<repetition>` values above 50,000 can take a few seconds and most problems dont require more than 1000._  

This will then perform the training of your network and periodically display information about the training process in the log.