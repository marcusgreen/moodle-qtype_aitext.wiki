
A code pull from ByCS on 6th Feb introduces a new Template system. This brings the question type in line with standard ways of dealing with LLM's and initial testing has shown significant improvements in the quality of responses.

### New Features

- **Structured Prompt Template System**: Admins can now configure a central prompt template with placeholders (`{{role}}`, `{{questiontext}}`, `{{aiprompt}}`, `{{markscheme}}`, `{{defaultmark}}`, `{{response}}`, `{{jsonprompt}}`, `{{language}}`)
- **Role Prompt Setting**: New admin setting for defining the AI's role/persona
- **Expert Mode**: Question authors can take full control of the prompt by including `{{response}}` in their AI prompt, bypassing the admin template
- **Expert Mode Template Button**: UI button in the question edit form to easily insert the admin template for customization
- **Confirmation Dialog**: Detailed explanation of expert mode with all available placeholders when activating

Is this a good response to the question [[questiontext]].

The equivalent with the new system is double "curly braces". So instead of [[questiontext]] it is now {{questiontext}}.

It introduces a new button in the question editing form button "Use export mode template.