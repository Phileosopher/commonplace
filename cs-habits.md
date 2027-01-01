
# Habits of successful software developers

Besides general [goal-setting](success-3_goals.md) and [productivity skills](success-4_routine.md), good coders require a variety of other "soft skills" to do well.

## Understanding the system

Good coders don't just sit down and type out code without knowing what they're doing. They're trying to accomplish something with a variety of [computer-based tools](https://github.com/philosaccounting/toolbox) at their disposal.

So, they will need to write out "pseudocode". Instead of fussing with syntax and variables, they instead get the "big picture" by making an outline of the code.

Pseudocode has *hundreds* of forms. Like any [creative](mind-creativity-how.md)/[productivity](success-3_goals.md) system, you must make one that conforms to [how your brain works](mind-memory.md) and how you [understand](mind-understanding.md) things. However, there are a few good ones that most programmers use:

- Flowcharts
  - A graphical representation of a function and how it might flow.
  - Each block represents a conditional statement or loop, with the resulting conditions represented as lines.
- Chronological Order
  - Write out each element, step by step in *excruciating* detail, of what the program will do.
- Functionality Planning
  - Write out each of the features the program should have, then examine all the functions necessary to make the program work.
  - This is a bit like the flowchart, but scaled out across the *entire* program.

As much as possible, use the programming language that is closest to the problem domain.

- Have the abstract problem first, and then work downward into the implementation.
- Whatever the user's language is or the existing software's code was made in, use that.
- There are some people who disagree wholeheartedly with this approach (e.g., [Rust](cs-langs-specific-rust.md) enthusiasts), but they're often focused on a [religious](religion.md) motivation far more than a practical one.

Usually, the OS or the compiler doesn't have the bug, and it's the application. Further, it's usually the application far more than a third-party product, library, or plugin.

## Broad understanding

The greatest thing any technical mind can do is to learn things that have nothing to do with their craft. This requires constant curiosity, and is therefore a [personality characteristic](people-personality.md) far more than a skill.

One skill they *can* foster is to be constantly critical of everything. Just because something "works" doesn't mean it's optimal, and correlation never proves causation. This applies to oneself *and* others' created works.

One side effect of a high-quality developer is that they're going to be a jerk by many people's judgment. There's simply no way to have a healthy criticism of all things and also be nice. This doesn't mean they can't be polite or kind, but there's a certain disagreeableness that comes with mastery of the domain.

However, the dominant offset for any rudeness is in proving the matter. Great developers use real data and accurate conditions instead of simply speculating.

The easiest way to keep knowledge is in plain text, which will never become obsolete.

- It becomes the easiest way to [debug and test](cs-software-redesign.md) everything.
- It's also abstract enough to never technically *run* anything, but that may change with [machine learning](cs-ai-ml.md) someday.
- In practice, "generic programming" is the easiest way to first build programs.

## Experiment

Use as many traces as possible to track your actions.

- Many times, printing output at different points helps you to see what you're doing and how you're failing.

To avoid surprises, make spitball estimations of what you think will happen.

- Most of the time, just throwing something out there without any clue can create issues you didn't expect.

Make constant prototypes.

- The value isn't in what you made, but in what you learned to make it.

Resist panic when [debugging](cs-software-redesign.md). Instead, take a deep breath and think about what could be causing it.

## Optimization

Since that person is in front a computer all day, practically every day, they will do everything they can to [optimize their routine](success-4_routine.md), even if it's eccentric:

- Set the computer up higher to work while standing, or place it on a treadmill to permit walking while working.
- Adopting an odd [keyboard](cs-keyboard.md) or [mouse](cs-mouse.md) that maximizes ergonomics.
- Getting *extremely* high-resolution [computer screens](engineering-screen.md).
- Disabling features in the operating system, or simply downgrading the entire operating system to a lower set of features (e.g., [command line](cs-cli.md)-based).
- Using a less visually-appealing [IDE](cs-software-ide.md) that's more keyboard-based.

Computers are extremely good at doing the same thing over and over, but not great at [creativity](mind-creativity.md). Plus, creativity is generally more fun. For that reason, developers do themselves a tremendous favor when they hand off anything that remotely bores them to the computer.

- Even if there's no room for direct automation, text substitution is tremendously powerful (replace "a" with "abc").
- Further, well-[organized](organization.md) [habits](habits.md) that generate consistent cues can work interchangeably and synergistically with a computer.

Beyond direct efficiency, the less-than-obvious reason for this "yak shaving" is because they are trying to avoid any technical debt.

- Badly written [documentation](language-text-documentation-cs.md), terribly commented code, and arbitrary constraints in code that "works" are all time-consuming traps waiting to be sprung later on.

The most ubiquitous situation, however, is to make sure things are reusable.

- This goes hand-in-hand with the [DRY principle](cs-lawsaxioms.md): try to only indicate something once.
- Expert developers, like expert [productivity masters](success-4_routine.md), learn to recurse the cycles as well.

One of the ways to optimize code is to use a Huffman code, which is an algorithm built around the following to speed up availability:

1. Calculate the estimated chance of a particular value of code representing as an input.
2. Organize the code reference linearly relative to its chances of appearing.

## Incremental improvement

There's a nasty tendency for programmers to fall into two possible errors:

1. Caring about their craft so intimately and passionately that they spend all their time endlessly optimizing.
2. Ignoring clear opportunities to optimize because it takes too long, so the technical debt sticks around.

The ideal middle ground is to improve it as you go.

- Fix the bugs as you see them in the code, update the documentation as you see problems, and generally work as much as possible on any specific object you're interacting with.
- Fixing as you go is a [standard productivity trick](success-distractions.md), but works in computers as well.
- Don't leave bad designs, wrong decisions, or poor code ("broken windows"). Fix it or board it up to avoid risks in the future.

Nothing is really set in stone, so expect constant change.

- It's worth persevering to attain the [philosophically](philosophy.md) most unmoving domain, but the human condition makes this a never-ending quest that will never be fully realized.

When refactoring, make sure you're not adding functionality at the same time.

- It's very easy to see ways you want to improve something while you're fiddling with it.
- However, that's technically two tasks, and working on both will increase the chances you won't finish it.
- Further, that effort to improve things that may only take a few minutes may become a few hours or days. You never know.
- Instead, if you're refactoring and see improvement, add it to your to do list to give yourself a precise contract for the scope of what your future self wants to do, and come back to it later.

Further, change your schedule as you iterate.

- You're likely to see what works and doesn't work, which will change your project estimation.

## Compartmentalize

As much as practicable, things in any [network](cs-networks.md) must only be affected by the things you want them to be affected by.

- Everything should be self-contained, independent, and with a single purpose.

Aim for local domains as much as possible more than global.

- There's a pretty good chance "test_result" will come back to bite you 4,000 lines of code later.

## Never say "impossible"

Everything is possible, given enough constraints. Mankind could conquer beyond the universe if it weren't for things like death and time.

Therefore, good developers always indicate what's actually possible. [There are always tradeoffs](engineering.md), and the details keep the non-engineers educated on why something may not be a good decision.

On the other end, engineers have a nasty tendency to overimpose their will on other people. Everyone must [make decisions](mind-decisions.md) for themselves.

If we're being entirely blunt, the true movers and shakers of [large organizations](groups-large.md) have spent so much time [specializing](jobs-specialization.md) with people that their technical skills suck by comparison.

- The consequence of this reality is that most people-minded people are busy asking whether people will accept a [trend](people-trends.md) far more than the [engineering](engineering.md) or [design](engineering-design.md) of the matter.

And, contrasting-wise, many engineers are so technically-minded that they forget that human beings must use the product.

- The users' judgment, as subjective as it may be, is the only true determinant of quality.

## Good tooling

The [command line](cs-cli.md) is ideal when GUIs give any headache, since it removes a node of possible failure.

The [editor](cs-software-ide.md) doesn't actually matter as much as the ability to wield it, and it should be an extension of your hand.

- However, whatever editor it is, it should be configurable, extensible, and programmable.

Have a good [source code control system](cs-software-versionctrl.md), which is a time machine that allows you to go back if you dug yourself into a hole.

Since so much of the work involves text manipulation, it's worth knowing a text manipulation language that will do some of the work for you.

Further, like welders make tools that make tools, great developers write code that writes code.

## Accepting failure

You *will* break something or incur some tremendous technical debt somewhere.

- Accept the problem, since it's there irrespective of whose fault it is.
- If it's in your world, it's your problem, and someone needs to fix it.

Learn to give up early. A dead program does a lot less damage than a broken one.

## Acceptance of "good enough"

Persevering in programming is extremely hard because the perfect logic of computers breaks down in computer code. Computers and their code are so deeply complex and challenging, and a developer is *constantly* learning better techniques, that it's impossible to get anything absolutely perfect or write perfect software.

For that reason, programmers have to accept they'll only get things that work well, but are never perfect. Later, they can [always optimize](cs-software-redesign.md), but getting an alpha out is the hardest challenge, and [version 1.0](cs-software-versionctrl.md) is typically a much more grandiose vision.

To stay accountable, developers should build with [contracts](people-contracts.md) in mind:

- The code should do no more and no less than it claims to do.
- Document and verify the claim before you start.
  - Before you begin, resist accepting absolutely anything unless you fully understand it.
  - Promise as little as possible in return.
- If you aren't clear and end up over-promising, you are guaranteed to do more than you expected.
