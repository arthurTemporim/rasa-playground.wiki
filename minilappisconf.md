# RASA outside in

`10/15/2018`

## What is a bot?

* [hubot](https://hubot.github.com/docs/scripting/)
* ![botkit](https://botkit.ai/docs/studio_script_author2.png)
* ![manychat](https://xxsvtflq3p-flywheel.netdna-ssl.com/wp-content/uploads/2017/10/ManyChat_Flow_Builder_Arrange_1-min-2048x1438.png)
* ![botpress](https://botpress.io/docs/latest/images/GettingStarted_TriviaFlows_FlowWideOnReceive.gif)

### What all bots have in common?

1. Things the bot need to **understand**
2. Things the bot can **say**
3. **A way to merge everything**

### What is different about RASA? (3)

* [RASA stack](https://rasa.com/products/rasa-stack/)

## outside RASA 

![rasa stack](https://rasa.com/assets/img/rasa-ecosystem.png)

1. [RASA NLU](https://rasa.com/docs/nlu/master/quickstart/)
2. [RASA core](https://rasa.com/docs/core/quickstart/)
3. [RASA core sdk](https://github.com/RasaHQ/rasa_core_sdk)

## Inside RASA

### Minimal RASA bot

* **core**
  * domain.yml (2. Things the bot can **say**)
  * stories.md (3. **A way to merge everything**)
* **nlu**
  * nlu.md (1. Things the bot need to **understand**)
  * [nlu_config.yml](https://rasa.com/docs/nlu/master/choosing_pipeline/)

### Training the bot

### Using the bot

### Analyzing the bot

### What happens inside RASA