When using the tool_aiconnect back end (see https://github.com/marcusgreen/moodle-qtype_aitext/wiki/Selecting-a-Back-End)
It is possible to configure different questions to use different models. This is based on the 
tool_aiconnect | model
Field in settings available at

admin/settings.php?section=tool_aiconnect

<img width="1249" height="148" alt="image" src="https://github.com/user-attachments/assets/f2f96b92-84d5-481d-a50a-2cc02be26d7e" />

If No model is selected it will default to the first in the list. The models must match those available from the inference provider For example the OpenAI models can be viewed here
https://platform.openai.com/docs/models

Models come with different costs so it is worth experimenting with the best price performance combination, though the cost for processing Question prompts is typically quite low. To get the required string click on the icon related to the model

<img width="626" height="149" alt="image" src="https://github.com/user-attachments/assets/3b5b1ded-f83f-4d21-b083-b0510ac1bd6a" />

Which currently returns
gpt-5-nano-2025-08-07

And paste as the first item in the model box (see first screenshot). Note that inference providers can "retire models" which may break the setup. So if gpt-5-nano-2025-08-07 is replaced by gpt-5-nano-2025-08-08

The setup may stop working




