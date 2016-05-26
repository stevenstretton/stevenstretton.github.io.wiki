If you have a error and you want to know on where in the commit the error first occurred, but there is loads of commits. Rather than going through every commit you can tell the system to narrow down the search of which file has the failure.

You will require git log to show all the commits as you will need the commit hash code:

' $ git log
commit 1234abc567def89
Author: Steven Stretton <someone@email.com>
Date:   Tue Apr 12 10:13:48 2016 +0100

    commit stashed stuff

commit 1234abc567def88
Author: Steven Stretton <someone@email.com>
Date:   Tue Apr 12 10:02:52 2016 +0100

    Hopefully all ok

commit 1234abc567def87
Author: Steven Stretton <someone@email.com>
Date:   Tue Apr 12 09:44:34 2016 +0100

    Remove milestones stuff that shouldnt be there

//and so on...
`

To begin, enter the following:

'$ git bisect start '

This initialises the start process, of git bisect.

Now you will need to find out which commit worked before it started failing, you will need to know which commit this is (as unfortunately git bisect doesn’t do this for you). But once you find the working commit file (you may want to use git log for this) enter the following:

`$ git bisect good 1234abc567def89`

Next, when you find a commit that has bad code, enter the following:

'$ git bisect bad 1234abc567def88'

You will then get the following output (obviously with different commit code):

`Bisecting: 3 revisions left to test after this (roughly 2 steps)`
`[1234abc567def82] Grab changes from develop`

This narrows down your search of commits to find the first source of issue.
Run the test as normal, and see if the test fails. If it does enter the following:

``$ git bisect bad``
`Bisecting: 1 revision left to test after this (roughly 1 step)`
`[bc593af78761b63da3a98e1813769e997d39bebe] [SALES-60] Create Automation Tests for Account Change``

This will now give you the next commit that the system has narrowed down to you that can be tested.
Repeat the above test, and if it fails enter (git bisect bad) to narrow down the results.
Eventually, you will hit a test that will work, when you do enter the following:

`$ git bisect good`

You will then get the following output

`Author: Steven Stretton <someone@email.com>`
`Date:   Fri Apr 1 16:19:38 2016 +0100`

    `[PRO-1] A simple Project`

`:040000 040000 123abc456def789fgh 123abc456def789fgh M	PageObjects`
`:040000 040000 123abc456def789fgh 123abc456def789fgh M	Tests`
`:040000 040000 123abc456def789fgh 123abc456def789fgh M	Util`