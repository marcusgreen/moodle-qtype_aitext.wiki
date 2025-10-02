References to **slugs** in this page mean a keyword wrapped in double square braces which will be treated as instructions to the processing of the text.

By default every prompt in an AI Text question gets some manipulation and "wrapping" before it is delivered to the external LLM. 

For example where the prompt is 

"Explain if there is anything wrong with the grammar and spelling in the text."

This will be wrapped as

"in ``[[Yesterday I went to the park]]`` analyse the part between ``[[ and ]]`` as follows: Explain if there is anything wrong with the grammar and spelling in the text. Set marks to null in the json object. Return only a JSON object which enumerates a set of 2 elements.The JSON object should be in this format: {feedback":"string","marks":"number"} where marks is a single number summing all marks. Also show the marks as part of the feedback. translate the feedback to the language en"

This is helpful for people who are novices at prompting but limits what more experienced people can do and also limits what can be done in terms of innovation.

This proposal is for a new slug in the form ``[[expert]]`` which will bypass the wrapping and send the prompt to the external LLM. It will only work if the prompt includes the  ``[[response]]`` slug which contains the response from the student. It will require each prompt to add on any information relating to the response being wrapped in json

An example of an expert mode prompt might be

[[expert]] Given the response [[response]] to the question [[questiontext] give an analysis of the English grammar. 

"in <<Yesterday I went to the park]] analyse the part between [[ and ]] as follows: Explain if there is anything wrong with the grammar and spelling in the text. Set marks to null in the json object. Return only a JSON object which enumerates a set of 2 elements.The JSON object should be in this format: {feedback":"string","marks":"number"} where marks is a single number summing all marks. Also show the marks as part of the feedback. translate the feedback to the language en"

There is a widespread use of << and >> for placeholders and expertmode would allow for the use/reuse of prompts that do that. It may also be of use where [[ and ]] have a special meaning, e.g. maths or programming and expertmode could mitigate any confusion.

There will be a new plugin setting called expertmode. By default this is unchecked and the [[expert]] slug will be ignored.

