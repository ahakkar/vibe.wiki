The intent classification model will detect the intent in the given user's input and return response as json format.

Intent classification from home assistant: https://github.com/home-assistant/intents/?tab=readme-ov-file

![intents_1](https://github.com/user-attachments/assets/5aff1915-d41f-4bdd-882e-c82f0ae02ed0)
![intents_2](https://github.com/user-attachments/assets/1b90c91e-88f1-42d6-8dcc-5228eb887186)

The intent model will return the intent and other functionalities will be executed for that intents

The intent recognition matches the user input with pre-written intent sentences. The recognition is most accurate with simple sentence structures that are not too similar with other sentences.

The sentence syntax has some specialities:
 - Words in square brackets [] are optional 
 - Words in round brackets () separated by the pipe symbol | are alternatives
 - Words in curly brackets {} are either wildcards (anything) or matched with a list of options

For getting the news the sentence structure is:
 - "(kerro | lue) [(lisää | uutinen | uutiset)] [aiheesta] {aihe}"

where aihe is pääuutiset, kotimaa, ulkomaat, talous or urheilu.
With an unknown {aihe} it will return instructions instead of the news.

For getting the current weather in the default location (Tampere)
 - "millainen sää on [nyt]"

For getting the current weather in the input location {sijainti}
 - "millainen sää on nyt [paikassa] {sijainti}"

For getting a weather forecast in the default location (Tampere)
 - "millainen sää on {aika}"

where {aika} is tänään, huomenna, ylihuomenna or tällä viikolla

For getting a weather forecast in the input location {sijainti}
 - "millainen sää on {aika} [paikassa] {sijainti}"

where {aika} is tänään, huomenna, ylihuomenna or tällä viikolla