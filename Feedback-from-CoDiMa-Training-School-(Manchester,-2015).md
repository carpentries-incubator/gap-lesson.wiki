This the text from the sticky notes, without alterations.

## Tuesday afternoon session: GAP lesson, instructor Olexandr Konovalov

I forgot to ask for stickies at the right moment and received only one green
note: "Overall session was excellent! Especially having some quiz meanwhile!".
But GAP lesson will be continued on Wednesday, so we will hopefully hear more.

I had one hour and covered the
[1st part of the lesson](http://olexandr-konovalov.github.io/gap-lesson/01-command-line.html)
almost completely. I had to shorten list operations just demonstrating them on
screen without typing, and also omit `WriteGapIniFile` which I have to show tomorrow
instead.

I've connected to a remote VM running Windows to show some customisations of the
shell, and that seemed to be useful. `SetHelpViewer("browser")` caused some problems
- while it was useful to be informed about them, for the 1st lesson it's better to
use the text-only help to ensure that the same output is seen on all operating
systems.

Another remark is that the instructor should start GAP with `-r` options or maybe
in a dedicated user account to avoid interfering with own GAP settings e.g.
locally installed packages and other content of `.gap` directory.

There were interesting questions on EtherPad at
http://pad.software-carpentry.org/2015-11-16-manchester-codima,
and questions arising in the audience were helped effectively by
Nick and Michael. There were two quizzes answered on EtherPad
(as Dima pointed out, the quesiton on `Filtered( Partitions(10), x -> 5 in x);`
could be formulated better) and one final challenge.

## Wednesday morning session: GAP lesson, instructor Olexandr Konovalov

### Green notes:

* Examples great, well presented, good pace

* Good idea to teach attributes

* Good. I have learned new stuff!

* The lesson has so many examples. That is quite good.

* I found GAP sessions very useful! Fast paced, but manageable (any faster
  would be too fast)

* Was good to hear about advanced features like methods + attributes.

* Very well-explained.

* Thanks a lot we looking for more interesting stuff

* The GAP lecture was good. Useful to me (and old user) as I learnt few things
like the .tst file et cetera.

* Learning about attributes was helpful.

* Good: meaningful examples

* It was cool to be looking at a research style problem

* Lots of useful "good practise" stuff e.g. using functions + test files

* Debugging e.g. in functions was good to learn

* Good use of exercises

* Useful links about more efficient ways of doing things, manuals, etc.


### Red notes:

**Use of dual screens:**

* Would be good if the display was split screen so we could view the .g files
being edited in nano and what was going in the terminal at the same time.

* Jumping between the nano window and GAP window makes it hard to keep up.
Is it possible to have both displayed simultaneously?

* Multiple projector setup would be useful for code/GAP screens

* It would be good to have a 2nd screen showing <unclear word> commands.

**Pace of the lesson:**

* Sometimes it was hard to keep up with what was happening because
things were taken off the screen too quickly.

* Possible improvement: slightly slower pace when students are expected to
repeat the exercise. It is difficult to type in commands and listen to the
discussion at the same time.

* Quite fast-paced

* The pace was a bit fast compared for the first few days for someone
who has not used GAP before or programmed much in general. But I will manage
with the links to the manual and CoDiMa web links.

**Content of the lesson:**

* Would be good to hear about what GAP offers to someone interested in
computation but not specifically group theory.

* What about the algorithmic part? Maybe some well-known algorithms etc?

**Other:**

* Main parts would be helpful on board to refer to.

* More use of EtherPad, e.g. put scripts for functions on there

* Perhaps the files we write could be available online in case someone
falls behind or is slow at typing

* Too many feedback requests!!!

## Remarks on the GAP lesson (OK)

This was a beta-testing of the lesson on GAP, which I have started to develop
under the EPSRC-funded CoDiMa project. I was inspired by other lessons, in
particular shell and Python lesson, and built a story around a research like
problem, showing how a GAP beginner (possibly a 1st year PhD student in algebra)
could look for the necessary information in the system and build up their
skills from working with command line to writing scripts, organising code into
functions, using regression tests and using GAP as a tool to find examples and
counterexamples.

The content seemed to be well received - most of the red stickies are related to
the pace of the lesson and the lack of the 2nd screen, but not to the content.
The next step is to polish the beta-version of the lesson in a more collaborative
way, and attendees were invited to practice their Git+GitHub skills by helping to
improve the lesson and submit new issues and pull requests at
https://github.com/olexandr-konovalov/gap-lesson as a kind of a post-lesson support
that I can provide.

I agree with all feedback regarding the pace of the lesson. This was the 1st time
it is taught, and no previous timings were available. It happened that on Wednesday
I started a bit too fast and had some spare time at the end. I will take into
account that, and will also try to use EtherPad more proactively next time, and
also will not switch back and forth between screens so fast if I would be teaching
in a single projector mode (splitting screen horisontally or vertically is not a
very good option in this case, unless you can make the font smaller to fit more
text not losing readability). However, the links to download both files (which
are stored in the lesson's `code` directory) were posted on EtherPad prior to
the lesson.

For the record, I'v spent 1 hour on Tuesday to cover "First session with GAP"
and left "Some more GAP objects" for self-study. The rest ("Functions in GAP",
"Using regression tests", "Small groups search", "Attributes and Methods" and
then walking through http://olexandr-konovalov.github.io/gap-lesson/discussion.html
and helping to customise GAP with `WriteGapIniFile`) took 3 hours on Wednesday.

The lesson was not intended to cover the algorithmic part - that is planned to
be covered later in the school which runs for 5 days and is continued after the
Software Carpentry. The same is about what GAP offers to someone interested in
computation but not specifically group theory - we would like to teach practical
skills using which learners will be able to find themselves what GAP offers for
their field and explore this efficiently. They should be able to get more information
during the subsequent days of the school, for example at the "Bring your own problem"
session. In the future, the may be other lessons based around other problems and
intended for more advanced level.


## General remarks (OK):

* Check if this is suggested somewhere in instructor's guide: how to enter `#` sign on a British Mac keyboard?

## General remarks (@widdowquinn):

* Agreed about Mac keyboards and the '#' symbol. This is a particular problem when using `Emacs`, as the key combination can have other meanings. Using `nano` means we don't have to think about it, but if someone insists on `Emacs` it could come up.