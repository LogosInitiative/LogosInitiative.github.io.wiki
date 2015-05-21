One the final two issues ...

    la
    le
    lo
  
The other is the tanru/lujva compounds. One of the key ideas is that a *sumti is a bridi*.

    baj kla
    run + go
    run

In this case we want the arguments to merge according to their types (case tags).

    din gerk
    house dog
    dog house

But in this case, it is quite different. In this case we want the x1 slot of gerk to fit the x2 slot of din.

In Lojban it is left to the reader determine contextually. So much for being logical -- go with your gut ;) The proper Lojban was to handle the later is using `be`.

    din be gerk

This works well to attach the second argument of out head word to the primary argument of the modifier. If however, it was the third argument of interest, we would have to add an additional cmavo.

    din be fi gerk

And is it were not the first argument of the modifier we would need yet another cmavo.

    din be fi se gerk

It is all quite reasonable, more or less, but these sorts of relationships becomes increasingly important when tanru serve as lujvo, and, of course, wanting to be concise yet still logical.

So instead let us propose a BA series (putting aside for the moment any other cmavo that it would clobber).

    ba  attach x1 to x1
    be  attach x2 to x1
    bi  attach x3 to x1 
    bo  attach x4 to x1
    bu  attach x5 to x1

That helps us reduce our wordy last example to:

    din bi se gerk

That seem like a good idea, right? But there is a problem.

    din bi se gerk ba kla

Is the second link, `ba`, attaching to `gerk` or `din`? We might make a rule that requires that `ba` thru `bu` must always be given in order. That would alleviate any confusion in most cases, such as the one above -- `ba` must attach to `gerk` since it precedes `bi` in the standard order. But, of course, that is not a complete solution. 

Lojban also faces the same issue, and gives it's own incomplete solution using `bei`, should a second modifier be required. So for example, in Lojban we can distinguish the referents of following sentences.

    din be fi se gerk be kla
    din be fi se gerk bei kla

If we need a third argument however, Lojban just reuses `bei`, and all bets are off again. 

How do we resolve this issue completely? It helps to have a step back and look at what we have actually done by inventing the BA series. Does it remind you of any other series? Yes, it is essentially the same as the FA series as is applied to the top bridi. So one obvious solution to invent a third series for third tier uses. But how far do we go with that pattern? Will we need a forth level too? As it turns out, if we also use the  order rule, then we would only need as many series as there are possible arguments. Substituting as numeral for the `b`, the pattern for five maximum arguments is:

    bla 1a bla 1e bla 1i bla 1o bla 1u bla
    bla 1a bla 2e bla 2i bla 2o bla 2u bla
    bla 1a bla 2e bla 3i bla 3o bla 3u bla
    bla 1a bla 2e bla 3i bla 4o bla 4u bla
    bla 1a bla 2e bla 3i bla 4o bla 5u bla

I do wonder however, if this approach is a little disorienting b/c different series don't necessarily apply to the same level. For example, using XA series for the next tier, the following two sentence mean the same thing.

    din bi se gerk ba kla
    din bi se gerk xa kla

Both `ba` and `xa` attach to `gerk`. To attach to `din` would require moving the clause.

    din ba kla bi se gerk

Never mind that waste of all that cmavo space to accommodate five teirs. Nor the (rare) case of a sixth argument -- we are still screwed. We need to take things up a notch.
