# Wiki for consistent style when writing code or commit message

## Commit Message

### How to write a commit message 
- Separate the title and Body with a blank line
- Title
  1. Limit title to 50 characters
  2. Title starts with capital letters
  3. Don't put a period at the end of the title
  4. Use it as an imperative sentence, and not use the past tense
- Body
  1. Cut off every 72 characters to change the line
  2. Explain change and reason. Not about how to. about why and what.

### Struct of the commit message
```vim
[Type] commit message (#issue number)
<Blank line>
body
<Blank line>
footer

example)
[Feat] Change commit message (#4)

Write commit message detail

close #4
```

- Start with Type block in square brackets
- Finish with issue number in parentheses

> ### Commit type
> - Feat: Add new function
> - Fix: Fix bug
> - Doc: modify document
> - Chore: modify build-related files or package manager (ex .gitignore file modify)
> - Style: modify style (code formatting, semicolon change, change code without logic only style)
> - Refactor: refactoring code
> - Test: Test code or Test something

- If don't have an issue number can skip it.
- [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)

## Coding style

### C++
- [Follow the officially coding standard from Unreal Engine document](https://docs.unrealengine.com/4.26/en-US/ProductionPipelines/DevelopmentSetup/CodingStandard/)