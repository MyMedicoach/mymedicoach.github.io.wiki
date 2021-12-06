MyMedicoach is localized using the ICU message format.  
We recommend getting familiar with the format before translating: https://formatjs.io/docs/core-concepts/icu-syntax + https://format-message.github.io/icu-message-format-for-translators/index.html

**it is very important that you take the time to test whether your message gives the proper result when you use variables.** Test it here: https://format-message.github.io/icu-message-format-for-translators/editor.html

Only variables that are used in the english or french translation, or that are listed in the description for that message, actually exist. Any other variable will cause the translation to fail.

If during translation you notice you need access to a given variable to properly translate (eg. to add a plural rule), reach out to us about it and we'll see about adding it.

The translation file itself is private and located here: https://docs.google.com/spreadsheets/d/1P8Nv3eFLWv9c8o6xYnrQXmj3COtm19WaiPOr1lMxwP8/

## Final dots

Be careful about when you add a final dot.  
We typically do not include a final dot if:

- It's the text on a button.
- It's the label of an input/field.
- It's a value in a select / dropdown.

You can typically simply match the English translation. If you think we forgot to put a final dot in the English translation, feel free to tell us :)

## Characters

- Make sure to use non-breaking spaces instead of regular spaces when text elements should not be separated.
- Use `…` instead of `...` when you mean to use an ellipsis 

## Sentence Capitalization

Some sentences start with a Capital, others do not. There is a reason behind it but there is no exact rule we can give you for when to do which.

Your best course of action is to follow what the English translation is doing, unless the word in question is always capitalized.

## Variable Capitalization

Variables are case-sensitive. eg. `{br}` must stay exactly `{br}` and cannot be capitalized to `{Br}`. This only applies to variables.

## Common variables

- `br`: when a variable like this is available, it always means "insert a new line". Note that it is not always available.

## XML / HTML tags (`<b></b>`)

We use these for styling a part of the message differently. Some commonly used tags include:

- `<b>`, `<strong>` to make part of the message bold
- `<em>` to make part of the text italic
- `<p>` defines a paragraph

The closing tag (eg. `</b>`) must always come after an opening tag (eg. `<b>`).

Just like variables, they should not be translated or their capitalization changed.  
Just like variables, only use them if the description says they exist, or the English or French translations use them.