A Moodle site admin can change the global settings for AI Text by going to 

admin/settings.php?section=qtypesettingaitext

Scroll towards the end of the page and you will see


<img width="1100" height="105" alt="image" src="https://github.com/user-attachments/assets/1334232e-31aa-487b-8bfe-1159d14dd480" />

There is a checkbox called  Translate postfix. 


If this is checked a string is silently added to the end of the prompt sent to the llm containing the instructions

```
translate the feedback to the language .current_language()

```
Where .current_language() is converted with the preferred language of the current user. So for example if the student had Japanese as their preferred language the string would be

```
translate the feedback to the language jp

```
There is also a "Force langauge" course setting which will effectively set the user language preference within a course

<img width="675" height="149" alt="image" src="https://github.com/user-attachments/assets/5d24df02-90c7-44ac-af6f-5602df36db8a" />

A new Expert mode is currently under development that will allow a question creator to have total control over the prompt that is sent to the edternal AI/LLM. This would allow arbitrary setting of features such as language, but it would require a greater understanding of how to create prompts. This will be entirely optional, probably set by adding a tag such as `[[expert]]`


