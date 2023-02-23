Concluding Remarks

As you can probably tell by the lack of example code in this chapter, rootkit detection isn't easy. More specifically, developing and writing a generalized rootkit detector isn't easy, for two reasons. First, kernel-mode rootkits are on a level playing field with detection software (i.e., if something is guarded, it can be bypassed, but the reverse is also true—if something is hooked, it can be unhooked). [[2](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch07s04.html#ftn.CHP-7-FN-2)] Second, the kernel is a very big place, and if you don't know specifically where to look, you have to look everywhere.

This is probably why most rootkit detectors are designed as follows: First, someone writes a rootkit that hooks or patches function A, and then someone else writes a rootkit detector that guards function A. In other words, most rootkit detectors are of the one-shot fix variety. Therefore, it's an arms race, with the rootkit authors dictating the pace and the anti-rootkit authors constantly playing catch-up.

In short, while rootkit detection is necessary, prevention is the best course.
Note

I purposely left prevention out of this book because there are pages upon pages dedicated to the subject (i.e., all the books and articles about hardening your system), and I don't have anything to add.

[[2](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch07s04.html#CHP-7-FN-2)] 2 There is an exception to this rule, however, that favors detection. You can detect a rootkit through a service, which it provides, that can't be cut off; the inpcb example in [Finding Hidden Ports](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch07s02.html#finding_hidden_ports) is an example. Of course, this is not always easy or even possible.