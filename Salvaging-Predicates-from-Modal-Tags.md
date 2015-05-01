**This document discusses the nature of Lojban's modal tags; why they are antithetical to a predicate based language; and how they might be removed from the language by using an alternate approach.**

If you are familiar with both Loglan and Lojban, you are likely aware of Loglan's optional case tags and Lojban's modal tags. The two are closely related the later being a outgrowth of the former.

-----

## Surely Your Joking, Mr Logic!

I am starting to wonder if the whole idea of a predicate-based language, at least in the form that Loglan/Lojban  render it, is a joke. What makes me say that? That more I consider the Modal Tags (CLL, Ch. 6 Sec. 17) the more the idea of arguments slots seems childish. With the potential exception of a few tags, Lojban could be spoken without ever using arguments. Consider:

    mi cu klama seka'a ti ra'i le mi zduni zau le mi mamfa
    I go to here from my home approved-by my mom

Other than the initial `I cu klama` no predicate arguments were utilized in this sentence. And even the one exception could be replaced with `goa mi`. It's modal tags all the way down. So what is the point of arguments exactly? Is is merely brevity? The ability to shove the same meaning into:

    mi cu klama ti le mi zduni zau la mi mamfa

That make sense for the first two arguments. The third is on the fence. Beyond three it is clearly moot, considering how hard it can be to recall what those arguments slots mean. Which is probably why almost all modern natural language work in this very way -- a simple SVO structure and modal tags, called *prepositions* for everything else.

To be perfectly clear about all this, it is important to realize that modal tags are not case tags. They do not simply give a name to an argument slot. Rather they are predicates in themselves.

If we have a sentence.

    mi cu klama 
    I go

And we add a modal tag,

    mi cu klama gu'a le dargu
    I go above the road

What are we really saying? The problem here is we tend to read this like it English, but it is not. This is not saying, the place I am going is above the road. To do that would require using a *destination* tag. Rather this is simple saying that the act of going as a whole was above the road. This is more obvious if we add add a destination.

    mi cu klama la baston. gu'a le dargu
    I go to Boston above the road.

If we were to write this out in functional predicate style it would be like this:

    gu'a(klama(mi, la baston), dargu).

Does it seem odd that `gu'a` is a predicate? It should, because somehow gu'a in this sentence is acting as both a tag and it's own predication. When we use case tags, we are essentially assigning places of the predicate by name, a type of pronoun assignment. But when we add a tag that is not part of the predicates definition, we are effectively adding a predication that takes the original predicate as an argument.

This is what concerns me, because it means that the special tags might not be very necessary. Rather we simply need a predicate that means the same and a pronoun to refer to prior predication, e.g. lets say `du` refers to the last predicate and `gutta` is a predicate that means `x is above y`.

    mi cu klama la baston. .e du gutta le dargu
    I go to Boston and the going is above the road.

No doubt this could be done with a relative clause too, something like

    mi cu klama po gutta le dargu poi la baston.

-----

Most of Lojban's modal tags are not in fact case tags. Rather they are a short-hand for abstract secondary predications -- a way to more concisely tack on an additional statement to a sentence. For example, the modal tag `sepu'a` which means "in-order-to-please", provides an brief way to say `pluka` on an event abstraction of the rest of a sentence.

    mi pu klama ti sepu'a lo mi mamfa.
    I came here to please my mother.

    lo nu mi pu klama ti ke'a cu se pluka lo mi mamfa.
    The event of my coming here pleases my mother.

Clearly this is nice convenience, but Lojban mistakenly characterizes this as a case tag. In fact it provides a mechanism for making your own tags.


    ...



I want to given an example, just to be clear about what I mean. Take the word `kam` as the root for `come/go`, than `kamdio` can mean place-that-is-gone-to. That makes perfect sense because `dio` is the tag of the first argument of `kam`. However, if one said `kamni'a`, literally `go down`, one might think that means place-below-that-is -gone-*to*. But it does not, because no where in that word is the idea of *to* actually mentioned. It could just as well be *from*, or *via*. In other words, strictly as given, it is non-nonsensical.

The modal tags of Lojban exemplify the limitations of the predicate model. Consider the definitions of the Lojban words for *run* and *go*.

    barja - x1 runs on x2 using limbs x3 with gait x4
    klama - x1 goes to x2 from x3 via x4 using means x5

It is quite natural for speaker of any natural language to speak of running to a destination. Not so for Lojban. To convey this idea one must use another word, a compound word formed from these two predicates. 

    bajykla - k1 runs to destination k2 from origin k3
              via route k4 using limbs b3 with gait b4.

Now what if wished want to add an additional clause. Perhaps the run is for a charity and we wished to describe the purpose of the run in our statement. No argument is provided for this in bajykla. Is there yet another word we can use? Not that I am aware, but we could of course make a new word. Yet, if we continued on in this technique for every conceivable facet of predication we would eventually end up with a dictionary that makes the Oxford Unabridged look rather quaint. An alternate approach would be to overload one word with every conceivable argument. But bajykla already has six arguments, one more than is allowed for any root word. Trying to remember five arguments on the bases of order is difficult enough -- argument four and five often are confused. Defining words with dozens of arguments is simply impractical, not to mention grammatically awkward.

To compensate for this, Lojban provides Modal Tags...

Is there a way to salvage the predicate system without resorting to modal tags? To do this would require a sophisticated predicate conjunction system that allow a speaker to combined predicates on the fly.

Consider barja and klama agian. A word designer took the time to marry them together in an orderly fashion and struct the compound term barykla. How could a normal speaker perform this task on they fly? 

Clearly the naive approach is just to combine the words and make the arguments in order.

    klama-barja - x1 goes to x2 from x3 via x4 using means x5,
                  x6 runs on x7 using limbs x8 with gait x9.

The issue of an exorbitant number of argument aside, it becomes immediately evident that positions x1 and x6 refer to the same role. This role, of the subject or actor, is very common. So we might assume the first arguments will always merge. However, this will not work in every case. Some predicate do not describe actions. Other may be organized in a passive tense. Moreover, arguments x4 and x7, as well as x5 and x8, might also refer to the same roles. We might be able to correct the issue by giving each argument of a predicate a *type*. When merging two predicates, if two types are the same than they are taken to be the same argument. This seems like a very good idea! But not coincidentally, this just leads us back to case tags. Argument types are essentially the same concept as case tags. And the same difficulties of assigning them in a consistent and universal fashion plague this approach. It could be done, of course, but then we may just as well use case tags.

Another approach is just to ignore the overlap of arguments and let the listener make that necessary assumptions. Thus if the speaker fills place x1 or x6, the meaning is the same. If they fill both x1 and x6 then it must be assumed they describe the same entity in two different ways, otherwise the statement is simply non-nonsensical. In the case of "using", if both are given, it is easy enough to assume two complementing means (e.g. legs and shoes). In other words, meaning of the combination is partly left to interpretation and context.

Is there a way the would avoid case tags and yet allow the speaker to be more precise? There is. But it might not be usable in practice. Instead of just combining the terms as we have with a metaphorical dash, we might combine them with a conjunction that literally describes the merger. For instance, we say `klama sa'a barja` where "sa'a" instructs the listener to merge the first arguments of the words.

    klama xa'a barja - x1 goes/runs to x2 from x3 via x4 using means x5
                       on x7 using limbs x8 with gait x9.

Much better, but it is easy to see how difficult this could prove to implement. What happens when the speaker tries to merge two arguments that aren't exactly the same, or worse, not at all the same? Perhaps we can limit the merger to eliminations, rather than mergers.

    klama xa barja - x1 goes/runs to x2 from x3 via x4 using means x5
                     on x7 using limbs x8 with gait x9.

Here `xa` simply removes the first argument of the second word. This pushes us back into the territory of interpretation a bit. The listener must infer from this elimination that the first argument of the first predicate is taking over the combined role of runner and goer. But that is a rather easy interpretation to make. In effect, we are leaving it to the speaker and listener to infer argument types from the meanings of the predicates and mutually interpret the conjunction without being overly obtuse, nor over type-strict.

Least we forget out original example, in addition to argument elimination, we need a way to say that an argument of one predicate is referencing the entire other predicate. This will allow us to to rephrase our first example something like (current use of `nu'a` aside),

    mi pu klama nu'a pluka ti lo mi mamfa.

Interestingly this become somewhat difficult to translate directly to natural language. We have created a new concept on the fly, a notion of "going-that-is-pleasing-to". Perhaps that is a sign that we have achieved something a natural language cannot.

If any such system were to be adopted it might utilize rafsi rather than whole words. In that case, we might expect something more like `klabajxa` instead of `klama xa barja`. These new words would be something in between metaphorical tenru, which adhere to the argument structure of the head word, and lujvo, which can have arbitrary alteration of arguments.
