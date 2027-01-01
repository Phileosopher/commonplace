
# How software is redesigned and fixed

Code can be finicky. Depending on the language, one missing semicolon or tab can mean the entire program doesn't work.

In fact, the only difference between a functioning computer and a failing one is literally 203 key characters of specific assembly code. The only reason we don't run into more issues is because engineers work tirelessly to make computer information as close to 100% reliable as possible.

## Errors

Errors come from 2 facts:

1. Computers do *exactly* what people tell them to.
2. People make mistakes in telling computers what to do.

Thus, computers make incredibly fast, incredibly accurate mistakes. These are called "errors" or "bugs".

Syntax error: the person writing the code didn't follow the instructions precisely. The [IDE](cs-software-ide.md) usually points this out before even running the code, (usually underlined in red) so the programmer can correct it before running the code.

- Function error: the system called a function that doesn't exist. The easiest fix for this, assuming the function exists in the code, is to move the function above where it will be first called. However, it may also be a matter of local versus global scope.

Runtime errors: it [feels](mind-feelings.md) logical, but isn't. They tend to crash the program, website, or computer because the computer has instructions that will *never* stop the functioning of the program. In the old days, the entire computer's operating system would freeze when it ran out of [memory](cs-memory.md), but these days the operating system will detect the "stack overflow" and shut down the program before the situation becomes too extreme.

- Exception error: the program is executing a command that doesn't work. This includes dividing by 0, accessing a data structure that doesn't exist, and converting data types incorrectly.
- Value error: the data isn't the correct value for working with it.
  - Index error: there was a call for an indexed data value that was larger than the list it referenced (e.g., asking for 12 in a 10-item list).
  - Key error: the specified key wasn't in a dictionary

Logic errors: when the computer did everything correctly, but the results are wrong. For whatever reason, the [information output](engineering-screen.md) doesn't match what *should* happen. These are frustrating because it *should* work fine, but the engineer successfully created something useless for their [purposes](purpose.md).

- Calculation error: the computer did the math wrong.
- Off-by-one error: somewhere the [computer's zero-based math](math-stat-cs.md) didn't convert to [human ten-based math](math.md).
- Loop error: The software looped an incorrect number of times.
- Zero division eror: the computer is trying to divide by zero.

Often, logic errors earlier in the code's execution will create runtime errors later. This is *extremely* common in complicated computer activities, such as [operating systems](cs-os.md) or [high-graphics](engineering-graphics.md) [games](cs-software-gamedev.md). Shrewd developers hide the error messages while the brilliant ones fix them.

Another easy way to avoid logic errors is to practice [good coding habits](programming-tech.md).

There are a *ton* of simple rookie mistakes with [file/folder management](cs-files.md) that create logic errors:

- Name error: naming the file/webpage incorrectly.
  - Further, names with spaces such as "My File With Spaces In It.html" will *not* work on older computers or code.
  - Failing to reference the correct file isn't always easy to catch. "CaseSensitive.txt" isn't the same as "casesensitive.txt" in Linux, but often is in Windows.
- Failing to reference the correct folder/path is easy as well. "./docs/image.jpg" is [*not* the same](cs-cli.md) as "../docs/image.jpg".
  - One of the easiest workarounds for this, counterintuitively, is to use relative references as much as possible, though it means that all the *other* references need to move with it if that file's location changes.

One good practice is to name the development folder with a space and, preferably, a permitted special character. That way, you can catch errors *before* someone else's computer runs it.

Platform errors: issues with the code once it hits the real world. This can include [network](cs-networks.md) issues, [hard drive](cs-memory.md) failure, invalid [file permissions](cs-infosec.md), and many more.

The easiest way to save misery long-term is to have preset error messages at the beginning of the code (e.g., "Syntax Error", "Runtime Error") or having a clear output that gives plenty of relevant information about the error. Even simply putting "error" as the last output of an else statement will go a long way to prevent misery.

## Debugging

You'll often fail. Most professional software engineers spend most of their time examining *others'* failures at implementing sound, rational logic. [Failure is normal](success-2_attitude.md).

To remove bugs, programmers have to "debug". This requires finding what you did wrong, then fixing it.

If you ever see an error message, read it:

1. If it's in a small prompt that quickly goes away, don't just click through it without reading it! Instead, take a screenshot or write down the error codes.
2. If the computer was programmed to be particularly helpful, it'll specify the line of code or memory address where it failed.
3. A few web searches for what it says will go a *long* way to discovering what's wrong.

Computers give a *lot* of information about runtime errors. They frequently store many log files *all over the [file system](cs-os.md)*. In fact, they can sometimes store so many "plaintext" error log files that it often creates [memory](cs-memory.md) bloat.

If there's a logic error, one way to find it is to modify the code to PRINT at various places in the code. By doing this, you can see what the computer has in memory at specific points in time and figure out if the failure happened before or after that point.

In a sophisticated program, you'll want to pause it at a certain point to see what it's doing. By setting a "breakpoint", you can pause the program until you press a key to continue. At that point, you can easily see what PRINT gave you before it overwrites it with something later on.

Fixing bugs can be complicated, depending on what you're doing. If there's a block of code you still want, for whatever reason, you can clarify all the code syntax as a "comment". That way, the computer will ignore it, but the programmer can still refer to it.

The secret to an easy time debugging is to run your program frequently as you work on it. This accomplishes several things:

1. You have many more variations of a "known good" program, meaning there are fewer steps to roll back when something fails.
2. Small issues can snowball *very* quickly with other small issues to create a horrifyingly huge issue, so you can spot them early on.

## Testing

What you test the software on matters tremendously. If you use a high-spec computer compared to most consumer computers (as most tech-savvy people are prone to having), you won't see the glitches from buffer overflow or slowdown from poor memory management.

The only way to thoroughly be prepared for publishing software is with an "end-to-end test", where you run *everything* live, and at the scale you expect to see. This is often difficult to set up individually, but [enterprise-grade](cs-distsys-enterprise.md) development practically needs it.

The attack surface is almost are several things that most developers do *not* think about:

1. What happens when someone enters any of the 1,111,998 possible [Unicode characters](cs-keyboard.md) that are *not* on a keyboard?
2. What will happen if someone mashes a *lot* of keys on the keyboard? Does this include key combinations (e.g., CTRL, ALT, CTRL+ALT)?

## Optimizing

Computer programs are often extremely slow when they're first designed. This comes from the fact that the programmer is simply trying to [make something that works](programming-tech.md) more than making something efficient.

A "callback" is computer code that references *other* computer code that will appear later in the sequence of the code:

1. Function A activates and asks for Function B.
2. (other code, where Function A is hung up)
3. Function B activates and returns something.
4. Function A uses whatever Function B returned.

Unfortunately, this can slow down the computer for several reasons:

- The computer has to move forward in the code to the callback function, then backward again to the original code.
- During that time, the code that's waiting on the callback function is "hung", waiting for further input.

There are some ways to fix "callback hell":

- Inside a function, don't reference another function that's inside it. Name and separate out functions into smaller roles.
- Whenever defining things, try to move them to the top of the function ("function hoisting"). The computer tends to grab the definitions, *then* execute the function, so it saves processing time.
- Break apart the tasks into modules that each do 1 thing. This becomes the beginnings of making [libraries and APIs](cs-langs.md).

## Teamwork

One of the advantages of working on a team is that other people can see things you can't.

The [Torvalds principle](philosophy-lawsaxioms.md) applies here, and most debugging can be done more effectively and easily if there are more people looking at it. This is why [open source](legal-ip-floss.md) can have financial benefits.
