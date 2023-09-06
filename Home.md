Welcome to the maybee wiki! This wiki is built to introduce the overall framework of the mahjong GPT-plugin project and demonstrate how to start contributing to the whole project. 

#  General objection
Do you want to improve your Riichi Mahjong playing skill? Have you consulted AI but got confused about why AI makes such a decision? Now we are building a new explainable AI Riichi Mahjong player, which you can easily interact with it through natural language with the help of GPT-plugins. Here is a demonstrative usage:
<img width="647" alt="mahjong2" src="https://github.com/RiichiUra3/maybee/assets/17527376/abf7e0ba-ebc9-44ea-aff9-cf26ee20c0cd">

This project is still in a very primitive stage and we're looking forward to your kind contribution!

# Pipeline
To achieve the final goal, we briefly divide it into 3 stages:
1. **Build the support for running our Mahjong agent.** We need to define how tables, hands, tiles, actions, player status, and all the information involved in a Riichi Mahjong game are properly encoded and represented in our model. Related codes are in [mahjong](https://github.com/Agony5757/mahjong). 
2. **Train a mahjong agent to make decisions.** We need to collect and create the datasets for training, build the training pipeline, test model's capability, etc. Related codes are in this repo (i.e., [maybee](https://github.com/RiichiUra3/maybee))
3. **Attach the agent to the GPT-plugin.** We need to design the protocol of the service, make hypothesis on the game for incomplete input, draft the prompt, and call proper agents. Related codes are in [plugin-mahjong](https://github.com/RiichiUra3/plugins-mahjong). 

# Where to start
While it depends on which part you would like to contribute, we strongly suggest you to first run the [test](https://github.com/Agony5757/mahjong/blob/Develop-EncoderV2/pymahjong/test/testV2.ipynb) before you dive in. Here is how you can do it:
```
git clone git@github.com:Agony5757/mahjong.git
cd mahjong
git checkout Develop-EncoderV2
pip install .
```
And use your preferred way to run scripts located in `pymahjong/test/testV2.ipynb`. If you meet any requirement issue, just install them and that won't cause too much trouble, I suppose. This test will give you a first glance how the game is created in gym, how Table / TableEncoder work for performing the actions and encoding the status, what the encodings look like, and how to get the result. 

After getting yourself familiar with the encoding, feel free to walk around to specific repo depending on which you'd like to contribute. 

* [Readme](https://github.com/RiichiUra3/maybee/blob/main/README.md) in this repo tells you how to prepare the dataset, train your model, and test the models. We have pretrained checkpoint for testing so it's a good idea to start from testing the model in the arena.
* [Readme](https://github.com/RiichiUra3/plugins-mahjong/blob/main/README.md) in the plugin-mahjong repo (actually the official OpenAI document) tells you how to get the plugin work on GPT-4.

If you meet any problems, feel free to communicate with us or post issues.