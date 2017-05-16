##Crib notes
`git rebase -i` rebase local commits<br>
`git rebase -i <checksum>` rebase starting with this commit in your log (good for skipping over merge problems)

#"Please _squash_ your commits."
This may be requested of you when doing a PR. Every time you commit changes to your working repository, you will be prompted for a commit message.  Over time, these messages will pile up and some may not be necessary (to see them use `git log`).  Squashing doesn't remove the code changes from the repository, it merely combines them together so two disparate commits are squashed into one (or three can be squashed into one, etc.)  As far as which commits should be squashed, that is a subjective matter (and lots of opinions abound on the subject), so I can't give an exact definition for that.  What I can do, is provide examples of how to use git to make these squashes in the first place.

## How to squash
The first thing to know about squashing commits is that you should only do it on your working repository (your branch or fork), and you should only do it to your commits.  Once your code has been pushed to _mainline_ or _upstream_, the commits should no longer be altered.  To see the commits on your working repository, execute `git log`:

![](https://sqbu-github.cisco.com/storage/user/1352/files/e07a566c-e95b-11e6-825f-148a13ba366d)

Above we have three code changes (_change #3_, _change #2_, and _change #1_).  Let's imagine that change #2 and #3 were the result of PR changes and they don't add anything to the log.  To _squash_ them we'll used `git rebase -i`:

![](https://sqbu-github.cisco.com/storage/user/1352/files/e8f15818-e95b-11e6-9a3b-d15b821fa91c)

This launches an editor where you can see each change listed out.  Note they are in LIFO order so the top entry is actually the oldest commit.  Also note that only the first line of each commit message is listed (if the message spans multiple lines, they still exist, they're just not shown).  The purpose of this screen is to choose which commits to squash with others.  The instructions in the editor explain how to do this, but in summary, you replace `'pick'` with `'s'` for any commit you wish to squash.  You must always have one `'pick'` commit remaining for the others to squash to, and in the case of multiple `'picks'` and squashes, they squash from bottom up to the next pick.

Normally, the squashed commits combine their commit messages with those above them, but if you use `'fixup'` instead by placing an `'f'` before the line, than that commit is squashed but it doesn't bother merging its commit message.

Another thing to note here is that you can `'reword'` any commit message by choosing `'r'`.  This should be done apart from squashing as doing it at the same time can cause problems. I'll show that later, but let's try just squashing first.

![](https://sqbu-github.cisco.com/storage/user/1352/files/932d8630-e95c-11e6-8aa8-d90061ab3a4c)

You can see I've asked to `'squash'` _chore #2_ and `'fixup'` _chore #3_.  Quit and save the changes ({esc}:wq{enter}).

![](https://sqbu-github.cisco.com/storage/user/1352/files/044e6dc6-e95c-11e6-9c81-e88a65545e80)

Git starts the rebase and gives me a follow up screen where I can edit the squashed commit message.  I could throw away the _chore #2_ message but if I wanted to do that, I would've used fixup instead.  Instead, I'll change it to say _more information on chore #2_.

Again, I quit and save, and as you can see in the log, I am down to one commit message.  I've _squashed_ my commits and am a good git citizen.

![](https://sqbu-github.cisco.com/storage/user/1352/files/5d889094-e95f-11e6-92b4-c384830b04ca)

## If things go wrong...

Okay, so what happens if you try and reword at the same time you squash?

![](https://sqbu-github.cisco.com/storage/user/1352/files/f2812584-e95b-11e6-91ba-1526de2331e0)

I've now asked to reword _chore #1_, squash _chore #2_, and fixup _chore #3_.  

![](https://sqbu-github.cisco.com/storage/user/1352/files/f9669f1e-e95b-11e6-9edf-e9930e00e688)

Since I've asked to `'reword'` _chore #1_, it's brought up an editor where I can do this.  I just make my changes and quit and save.  I'll change it to _Reworded chore #1_.

![](https://sqbu-github.cisco.com/storage/user/1352/files/fe297d96-e95b-11e6-9578-bddb08bb9381)

Uh oh, what happened? It seems that choosing to both reword and squash at the same time is not a good idea.  The log shows that it reworded _chore #1_ and squashed _chore #2_ but it didn't ask me to edit the commit message prior to completing the squash.  That's okay, it's just halfway through the rebase.  I can continue it with `git rebase --continue`.  This will bring up the commit editor and now I am back on my merry way.

![](https://sqbu-github.cisco.com/storage/user/1352/files/07652bee-e95c-11e6-8c39-99bb31fb9d7e)

If you end up with two commit messages in your log as a result of a `continue` you can then rebase them again.

