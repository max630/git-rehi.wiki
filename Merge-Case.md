Imagine there is some revision, and commit A:

    A

I implement feature F1:

    A->B->C

And feature F2:

    A->D

Both of these features pushed to different merge-requests in collaboration repository:

    A->B->C
     \
      +->D

But I really would like to have these features in my personal master before they are accepted, so before that, I merge them temporarily and continue on:

    A->B->C->E
     \      /
      +->D-+

Later, I discover that there are some problems in the features. I make some fixup to F1 (commit F) and to F2 (commit G). Also, I start some third feature (commit H):

    A->B->C->E->F->G->H
     \      /
      +->D-+

Now I would like to distribute commits to their features, and update the merge-requests:

    A->B->C->F->E->H
     \         /
      +->D->G-+

So, the rebase2 is the tool which is supposed to make the process easier. Unfortunately, before inner merges handling is implemented, still 2 run of the rebase2 are required.

First move the commit G:

    git rebase2 -i A

it will propose following TODO:

    pick A
    pick D
    merge C HEAD
    <merge message>
    .
    pick F
    pick G
    pick H

Now I move the `pick G` to the line before `merge` and save the TODO. After the rebase2 completed, resulting history will be:

    A->B->C----->E'->F'->H'
     \          /
      +->D->G'-+

Then move the commit F:

    git rebase2 -i --through B A

TODO will be:

    pick A
    pick B
    pick C
    merge HEAD G'
    <merge message>
    .
    pick F'
    pick H'

move the `pick F'` before the merge, save, wait till rebase2 finishes its job:

    A->B->C->F''->E''->H''
     \           /
      +->D->G'--+
