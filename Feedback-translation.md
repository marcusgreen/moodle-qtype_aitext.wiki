A Moodle site admin can change the global settings for AI Text by going to 

admin/settings.php?section=qtypesettingaitext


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
A teacher can "force the langauge within the course


