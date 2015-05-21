One the final two issues concerns tanru/lujva compounds. One of the key ideas is embracing that a *sumti is a bridi*.

    baj kla
    run + go
    run

In this case we want the arguments to merge according to their types (case tags).

    din gerk
    house dog
    dog house

But in this case, it is quite different. In this case we want the x1 slot of `gerk` to fit the x2 slot of `din`. In Lojban it is left to the reader determine contextually. So much for being logical -- go with your gut :wink: The proper Lojban handles the later using `be`.

    din be gerk
    house for dogs

This works well to attach the second argument of the head word to the primary argument of the modifier. If however, it was the third argument, we would have to add an additional cmavo.

    kla be fi gerk
    goes from the dogs

And if it were not the first argument of the modifier we would need yet another cmavo.

    kla be fi se din
    goes from that which the house is for

It is all quite reasonable, more or less, but these sorts of relationships becomes increasingly important when tanru serve as lujvo. And at the very least, we want to be concise as possible but still logical.

So instead let us propose a BA series (putting aside for the moment any other cmavo that it would clobber).

    ba  attach x1 to x1
    be  attach x2 to x1
    bi  attach x3 to x1 
    bo  attach x4 to x1
    bu  attach x5 to x1

That helps us reduce our wordy last example to:

    kla bi se din

That seems like a good idea, right? But there is a problem.

    din be gerk ba baj
    house for dogs that run -or-
    house for dogs that is running

Is the second link, `ba`, attaching to `gerk` or `din`? We don't know! To help alleviate this, we can make a rule that requires that `ba` thru `bu` must always be given in order. That would prevent any confusion in most cases, such as the one above -- `ba` must attach to `gerk` since it comes before `be` in the standard order. But, of course, that is not a complete solution. 

    din ba gerk be kla

Here we have a house that is also a dog (a house for fleas perhaps?), but is it the house of the dog that place gone to? This is still ambiguous. In some cases it won't matter, say if `din` only supported one argument, then the meaning is obvious. But how do we resolve this issue if that it not the case?

It might help to take a step back and look at what we have actually done by inventing the BA series. Does it remind you of any other series? Yes, it is essentially the same as the FA series as applied to the top bridi. So one obvious solution is to invent a third series for third tier use. But how far do we go with that pattern? Will we need a forth tier too? We could easily eat up a whole matrix of cmavo in the form of BAhA, supporting as many tiers as we could practically need. And, hey, order would no longer be important!

    din ba gerk ba'e kla

However, aside from the large use of cmavo space, one has to wonder if this approach is a little over the top. How often will we ever see `bo'e`, for example, and how hard will it be to keep complex usages of this system straight in one's head? Perhaps there is another way.

Lojban faces the same issue, and gives it's own solution using `bei`. So for example, in Lojban we can distinguish the referents of the following sentences.

    din be fi gerk be kla
    din be fi gerk bei kla

The word `bei` keeps the link attached to the first word, `din`. `bei` can be used to attach as many arguments as needed, but if we have a sub-clause, it requires a terminator. 

    din be fi gerk be kla be'o bei baj

Without `be'o`, the last `bei` would attach to `gerk` instead of `din`. The reason Lojban does this is a simple observation that usually only one argument is used. It's a practical consideration. Plus, beyond the third tier such sumti start to become fairly complicated and increasingly hard to understand. It is rare for them to reach this degree of depth, and the deeper it goes the rarer it becomes. 

So let try to work Lojban's solution in with our BA series and see what we get. The result is actually the converse of Lojban's. First, we stick to the order rule. That covers most cases, keeps things simple, and creates greater uniformity to word forms. When we must mark a new set to avoid ambiguity, that's when we add the extra `i`.

    din ba gerk bei kla

The `i` can always be added so no worries there if you are not sure if it is necessary.

The extra `i` doesn't go on `i` or `u` so well, so what we want to do is actually start the series in a different order, not `a e i o u`, but `i a e o u`, or some such alteration with `i` first. `ui` we can still manage as `/bwi/` (or if absolutely necessary `bu'i`).

