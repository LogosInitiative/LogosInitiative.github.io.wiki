# On Case Endings

## Ordinal Vowel

One of the more obvious adjustments that can be made to the Loglan or Lojban language is the agglutinative use of the last vowel of a predicate (brivla) as a way to select an argument slot. For example, assuming the typical order of `a e i o u`, we could thus say `klame` to mean a place-gone-to, or `klamo` to mean a route-traversed. These ordinal case endings would supersede the need for re-ordering cmavo such as Lojban's `se`.

... This adjustment also does nothing to alleviate the allomorph issue of rafsi/djifoa.

## Addressing Allomorphs

One of the primary goals of simplifying the Loglan/Lojban language is to remove allomporphs. Ideally there only needs to be one *rafsi/djifoa* per *gismu*. Without upsetting the most basic patterns of current morphology, this would require the first syllable of a gismu to be the core morpheme and the second syllable to play the role of a *modifier* -- the second syllable must not be essential to the meaning. To do this for Loglan/Lojban, we can take the first syllable (e.g. `CVC` and `CVV`) as the morpheme, and make the ending this auxiliary. The vowel of this auxiliary would simple identify the predicate slot, in order `a e i o u`. The consonant of the auxiliary would provide some refinement to the basic concept. For example, if `lib` means book, then `libja` might mean booklet. In this example the `j` is a *diminutive* case. However it might be possible that `j` would not mean the same thing for other words -- it could be contextual and thus vary in meaning in accordance with the particular rafsi/djifoa. This idea is very powerful, in that it allows words to be very productive in practice while also being more concise. Of course, as with anything so powerful there are some issues as well.

Since the auxiliary consonant no longer effects the root semantic there are about an order of magnitude fewer possible root words. This sucks with regard to the available word space. On the other hand it means there is less to learn to become a true master of the language. Moreover there is still a fair amount of space. Just in the `CCV` and `CVC` forms there are almost 3,000 possibilities. If need be, it is possible to add `CCVC`, `CVCC` and `CCVCC` root forms, in which case all worries of word space subside.

The more difficult issue is the auxiliary consonant's meaning. We can not just allow the meaning to be completely arbitrary because then it would become integral to the meaning of the root, and yet it seems impossible to create a [characteristica universalis](https://en.wikipedia.org/wiki/Characteristica_universalis) to adequately augment any root word whatsoever. One option for the consonant would be plurality, e.g. one, pair, more than one, many organized, many chaotic, many unified, etc. (One can actually get quite detailed in the concept of plurality). Yet I feel  agglutinative plurality might run too far against the spirit of the original Loglan. Of course, some will argue the whole notion of the auxiliary goes against Loglan's spirit, but it occurs to me that these modifiers could actually be quite similar to Loglan's [optional case tags](http://www.loglan.org/Loglan1/chap4.html#sec4.31)!
Which is really quite an awesome bit of synergy. It may just be that the work that others have done on refining the idea of case tags may well be applicable here, such as the idea of *case schemas* correspond directly to the idea of contextual meanings.

There is one glaring oddity however. Case tags and predicate slots largely serve the same purpose, although case tags can often extend beyond what position arguments can provide, nonetheless, using both can cause conflicting interpretation. The slot vowel and the case tag overlap in their application. For example, if `lib` means `x is a book written by y` then `libke` would indicate both an agent (k for kao) and author (e for slot *y*). How can we make any sense of this? But there is a systematic solution.

Given a definition of a morpheme, each slot should also be given a corresponding case, if applicable. For example,

    bil - ill; x1 (beu) is ill/sick/diseased with symptoms x2 (neu) from disease x3 (sau)

When forming a word from the morpheme, if one of the cases is used that occurs with-in the definition, that slot is moved to the front. So, `biln` has the definition:

    biln - symptoms; x1 (neu) are the symptoms of x2 (beu) from disease/illness x3 (sau)

If the morpheme does not have a corresponding slot, then it creates a new meaning, equivalent to adding our own slot using ... construct and placing it at the fore.

    bilk - illness vector; x1 (kao) gives/caused x2 (beu) to have symptoms x3 (neu) from disease x4 (sau)

So `bilbe`, `bilna` and `bilki` all have essentially the same meaning. The only distinction we can draw between them is a subtle difference in reference. In the first case, `bilbe` are symptoms of an *illness*. In the second, `bilna` are simply *symptoms* irrespective of who has them or from what disease they arise. In the last case, `bilki` are symptoms that arose due to a *disease vector*. So they all mean "symptoms", but each makes a particular emphasis drawn from the meaning of the root morpheme `bil`.

Another, perhaps better example, is `libla` vs `libme`. Both mean book. But the later means more specifically, a library book.

We are left to wonder if this is too much subtly and too much wasted semantic space. Or whether this subtly might prove exceptionally useful -- can we imagine a logical language also revered for its poetry?

This is the official list of Loglan's [Optional Case Tags]().

|   |     |       |              |           |                                               |
|---|-----|-------|--------------|-----------|-----------------------------------------------|
| B | beu | Bekti | (object)	 | '-/in'    | Patients, Parts, Properties                   |
| C | cau | Canli | (quantity)   | 'by/for'  | Quantities, Amounts, Values                   |
| D | dio | Dirco | (direction)  | 'to/for'  | Recipients, Beneficiaries, Destinations       |
| F | foa | Folma | (full)	 | 'in/of'   | Wholes, Sets, Collectivities                  |
| G | goa | Groda | (big)        | 'than'    | Greaters in greater/lesser than relations     |
| J | jui | Junti | (young)	 | 'than'    | Lessers in greater/lesser than relations      |
| K | kao | Kakto | (act)        | '-/by'    | Actors, Agents, Doers                         |
| L |     |       |              |           |                                               |
| M |     |       |              |           | Place, Location                               |
| N | neu | Nerbi | (necessary)	 | 'under'   | Conditions, Fields, Circumstances             |
| P | pou | Proju | (produce)	 | '-'       | Products, Outputs, Purposes                   |
| S | sau | Satci | (start)      | 'from'    | Sources, Origins, Reasons, Causes             |
| T |     |       |              |           |                                               |
| V | veu | Vetci | (event)      | 'by/via'  | Events, States, Deeds, Means, Routes, Effects |
| Z |     |       |              |           |                                               |

Before I realized the relationship I was searching for my own *characteristica univeralalis* to serve the purpose and came up with a similar list.

* cause/creator of (author of book, parent of child)
* lesser of (booklet, baby)
* greater of (tomb, teenager)
* time/place for (library, school or nursery)
* essential nature (childhood)
* essential aspect (words, youth)
* essential component (paper, childishness?)
* consumer of (reader)

And that is about as far as I got. As much as these seem universal, it also seems impossible to know if they represent the full range of possibilities. And they certainly aren't equally applicable. What's the time/place for a kumquat?

... what if we need more than 17 cases? ...


## Liberating the Tag

The idea is to simplify the language by using agglutinative case endings to build words from rafsi/djifoa stems. The heart of this new revelation is that a gismu can be defined as:

    gismu = rafsi + cmavo

You might be wondering how a cmavo acts as a case ending. The idea started with the notion of using the trailing vowel of a gismu (which has no semantic significance) as a predicate slot indicator. For example, `tavla` would mean talker and `tavle` would mean the one talked to. That seemed very nice, but it turned out to be insufficient. In attempting to simplify the morphology, it become clear that the entire final syllable needed to become agglutinative, not just the final vowel. So the question of what the final consonant would detail came to the fore. Initially a fitting *characteristica universalis* was sought, when it was realized that Loglan's optional case tags were just that. After further consideration, it became clear that keeping vowels as slot indicators was made redundant by the case tags, and the cmavo for the case tags worked perfectly well as the case endings.

This is how it works.

Given a definition of a gismu, each slot is also given a corresponding cmavo case, if possible. For example the definition of the rafsi `bil`.

    bil - ill; x1 (beu) is ill/sick/diseased with symptoms x2 (neu) from disease x3 (sau)

So `bilbeu` means a person who is ill, `bilneu` means symptoms, and `bilsau` means disease. We are however, not limited to these slots! Any cmavo can be used to indicate a variant meaning. For example, `bilcau` would mean the degree of illness.

To make this work well two adjustments need to be made to the morphology. 

1) No two rafsi can be otherwise identical but differing solely in voice of their final consonant. In other words, `lib` and `lip` can't both be rafsi. Only one or the other is permitted. This is a tough restriction, but it prevents a common difficulty of creating compunds.

2) Double consonants are permitted and are pronounced with aspiration. e.g. `lutto` is pronounced *lut<sup>h</sup>o*.

In addition, a number of new cmavo will probably need to be added. And some current camvo will likely have to change. In general the definition of any cmavo will have two meanings -- what it means standing alone, and what it means when used as a case ending. When those meanings are essentially the same the cmavo can be used as a case tag as well as a case ending. In some cases the case ending could have a very distinct meaning, particularly with cmavo that serve a grammatical purpose rather than a semantic one. In a few cases cmavo won't have a case ending definition, and therefore are never used as such.

If a `rafsi + cmavo` combination is not defined in the dictionary, then the meaning is considered general, very similar to the meaning of a tanru composed of the two in a nominal case. For other gismu, they take on a *gestalt* meaning and will be in the dictionary. For example if `lib` means book and `ma` is the cmavo for place. Then `libma` generally means "book place", but it has a gestalt meaning of `library`.

Here are the original Loglan case tags.

|   |     |       |              |           |                                               |
|---|-----|-------|--------------|-----------|-----------------------------------------------|
|   | beu | Bekti | (object)	 | '-/in'    | Patients, Parts, Properties                   |
|   | cau | Canli | (quantity)   | 'by/for'  | Quantities, Amounts, Values                   |
|   | dio | Dirco | (direction)  | 'to/for'  | Recipients, Beneficiaries, Destinations       |
|   | foa | Folma | (full)	 | 'in/of'   | Wholes, Sets, Collectivities                  |
|   | goa | Groda | (big)        | 'than'    | Greaters in greater/lesser than relations     |
|   | jui | Junti | (young)	 | 'than'    | Lessers in greater/lesser than relations      |
|   | kao | Kakto | (act)        | '-/by'    | Actors, Agents, Doers                         |
|   | neu | Nerbi | (necessary)	 | 'under'   | Conditions, Fields, Circumstances             |
|   | pou | Proju | (produce)	 | '-'       | Products, Outputs, Purposes                   |
|   | sau | Satci | (start)      | 'from'    | Sources, Origins, Reasons, Causes             |
|   | veu | Vetci | (event)      | 'by/via'  | Events, States, Deeds, Means, Routes, Effects |

This list is very general, as was intended, but for our purposes this makes it too limited. Instead we will want a more extensive and nuanced set of case tags.

General case endings are also cmavo. But most only have their meaning in the context of being the ending of a word. So for instance `mi` by itself means "I", but as a case-ending on a word it might mean "mine" or "personal".

### Nominal

|    |                                   |
|----|-----------------------------------|
|    | 1st Slot                          |
|    | 2nd Slot                          |
|    | 3rd Slot                          |
|    | 4th Slot                          |
|    | 5th Slot                          |

### Existential

|    |                                   |
|----|-----------------------------------|
|    | Nature, Essence  (e.g. childhood) |
|    | Spirit of                         |

### Casual

|    |                                   |
|----|-----------------------------------|
|    | Intentional Agent, Doer           | 
|    | Instigator, Incidental Agent      | 
|    | Patient                           |
|    | Recipient                         |
|    | Agent & Patient, Reflexive Agent  |
|    | Conceptual Creator (e.g. author)  |
|    | Material Creator (e.g. publisher) |
|    | Material Parts, Composition       |
|    | Means, Tool                       |
|    | Purpose, Goal                     |
|    | Circumstance                      |

### Spacial

|    |       |                                     |
|----|-------|-------------------------------------|
| si | sitfa | Place  (e.g. book place = library)  |
|    |       | At, Coinciding                      |
|    |       | Origin                              |
|    |       | Destination                         |
|    |       | Above                               |
|    |       | Below                               | 
|    |       | Front, Bow                          |
|    |       | Behind, Aft                         |
|    |       | Left, Starboard                     |
|    |       | Right, Portside                     |
|    |       | Inside, Within                      |
|    |       | Outside                             |
|    |       | Via, Route                          |
|    |       | Contact, Touching                   |
|    |       | Near                                |
|    |       | Within Range                        |
|    |       | Out of Range                        |
|    |       | Far Away                            |

### Temporal

|    |                                  |
|----|----------------------------------|
|    | Event                            |
|    | Time of                          |
|    | Starting                         |
|    | Ending                           |
|    | Before                           |
|    | After                            |
|    | Just Before                      |
|    | Just After                       |
|    | Long Before                      |
|    | Long After                       |

### Qualitative

|    |                                  |
|----|----------------------------------|
|    | Value of                         |
|    | Greater                          |
|    | Lesser                           |



And that is about as far as I got. As much as these seem universal, it also seems impossible to know if they represent the full range of possibilities. And they certainly aren't equally applicable. What's the time/place for a kumquat?

... what if we need more than 17 cases? ...

http://www.loglan.org/Articles/case-tag-theory.html


## Holy Grail

The Holy Grail of Loglan/Lojban morphology simplification is to remove the need for allomorphs, the rafsi/djifoa , and reduce the complexity of the rules for forming compounds (lujvo). The problem seems rather insurmountable. 

... explain the problem ...

But after a long and arduous hours of head-to-wall beating, a most crafty solution has arose. Curiously, I have to thank my love of the Arabic language (which I can't speak a lick of, btw) for the solution. You see, in Arabic when using adjectives (tanru) on a noun with a definite article, the article gets repeated. For example, "al-bytu al-kabiir", means "the big house". I always thought that seemed a bit confusing and rather redundant (and really perhaps it is), but that strange bit of grammar proved instrumental in finding the Holy Grail of simplification for Loglan/Lobjan morphology.

How it works is quite simple. Instead of gismu being the root words, rafsi/djifoa become the root words. So instead of `CVCCV` and `CCVCV` being the root forms, `CVC` and `CCV` are the root forms. Creating lujvo out of these is trivial.

    CCV + CCV = CCVCCV
    CCV + CVC = CCVCVC
    CVC + CVC = CVCCVC
    CVC + CCV = CVCCCV

The are only four rules that these compositions can violate, as listed in Chapter 3, Section 6 of the CLL. But all four can be eliminated with these additional provisions:

1. No two rafsi/djifoa can be otherwise identical but differing solely in voice of their final consonant. In other words, `lib` and `lip` cannot both be rafsi -- only one or the other is permitted. This restriction prevents the most common difficulty of creating compounds by opening up the morphology to previously impermissible clusters, such as `ds`. Instead the second constant in the pair dictates the voice and no ambiguity occurs, e.g. with `tz`. While this restriction is quite limiting, the effects are minimal because, it turns out, most Lojban gismu were already designed to avoid this clash.

2. Double consonants are permitted and are pronounced with an emphasis to ensure they are clearly recognized in the stream of speech. So far the options are:

  1. As in Italian, use gemination which is simply the lengthening the sound to be noticeably longer.
  2. As in Japanese, a slight pause is inserted between the two consonants. Sometimes this pause ends up sounding a bit like another letter, e.g. matto sounds like matsto.
  3. Aspiration/Pharyngealization. For example, `lutto` is pronounced *lut<sup>h</sup>o* or *lut<sup>x</sup>o*.
  4. Some combination or mixture of the above.

3. A clear distinction must be drawn between the clusters, `sc cs zj jz xk kx`. Some of the same rules as used above may work.

With those worked out, the rules for creating lujvo become effectively trivial.

The most significant issue these new rules present is the reduction in the root word space, as we have lost the third consonant from the old forms. This leaves us with only 800 (16x5x10) CVC and 240 (48x5) CCV possibilities. 1,040 roots, even with numerous gestalt combinations this number is pushing the boundaries.
Of course, the new triviality of making two-syllable compounds might mitigate this to some degree at least (consider how Chinese works). Moreover, one could argue that a *logical* language would have a small well thought out set or roots to combine with a well thought our small set of modifiers to produce a strong corpus of most the words anyone would need. Combining CVC|CCV + CV (1,040 x 80) provides for 83,200 possibilities. However, the vast majority will not form gestalt meanings. I suspect we will be lucky to reach even 10,000. While I have no doubt that with great effort and enough time the gestalt level can reach such a potential, it is questionable if it quite enough.

I have developed a possible solution to this limitation, but it entails a somewhat unorthodox adjustment to the phonology. If we allow *initial consonant pairs* in the form of `CCVC` this would give us an additional 2,400 roots (48 x 5 x 10). This is ten times the number just `CCV` provides. We can drop that form as a small cost. In exchange there will be no ambiguity in compounds, e.g. `CCVCCVC` can only be `CCVC CVC`. However, rules of stress will have to change to distinguish structure words, e.g. `CV CCVC,CV` could be construed as `CVC,CVC,CV` if the structure word isn't always stressed. This is the opposite of current rules. But (as if the wasn't enough already), I have never been found of the necessity of stress as the only means of word separation, and I am considering an interesting alternative of rounding a vowel that proceeds a consonant cluster. So `CV CCVC CV` would be `CV: CCVC,CV`. (And this just might make it possible to have `CCV` cmavo.)

But what about this Arabic thing? Well, that's the last piece of the puzzle. If we were just to drop `rafsi/djifoa` into sentence as they are we would discover a bit of a problem. Let's look at an example.

    bil vla cu tav

When speaking, how are we to know if `bil vla` is a tanru or the lujvo `bilvla`? It's ambiguous. So the trick is that a rafsi/djfoa has to be transformed into a gismu by adding a cmavo. In this example we will use `fa`, which is probably the most innocuous of cmavo becuase it simply refers to the first predicate slot. (To be clear it refers to slot of sumti it suffixes, not the selbri.)

    bil fa vla fa cu tav fa

We could even write these modifying cmavo as suffixes and viola! The sentence looks just like a normal Loglan/Lojban sentence.

    bilfa vlafa cu tavfa

However it's not necessary to do that, and seeing them for the separate words they are can be helpful. For instance the above could be written.

    bil fa vla cu tav

Because both the `cu` and the end of the sentence (could) allow us to make the demarcating cmavo optional.

We are not limited to `fa`, of course. A vast selection of cmavo already exist that can be used, including Loglan's case tags. And we can create more for the purpose should some become obviously wanting.


-----
## NOTES

We will us this Lojban sentence as for our example.

    mi cu klama la baston. la atlantas. le dargu le karce
    I go to Boston from Alanta via the road using the car

These are the definitions of Lojban words with added case tags. The tags are no where near exact, but thye suffice for the demonstration.

    klama - x1 (kao) goes to x2 (dio) from x3 (sau) via x4 (veu) using mode of transportation x5 (beu).
    dargu - x1 (beu) is a road or highway to x2 (dio) from x3 (sau) via x4 (veu)
    karce - x1 (beu) is a car or other vehicle for carrying x2 (pou) propelled by x3 (neu).
    barda - x1 (dio) is big in property or dimension x2 (beu) as compared to x3 (jui).

Now to fit the Logla' morphology lets reduce the words to the rafsi `kla`, `kar` and `bar` respectively.

    mi kla-cu dio la baston. sau la atlantas. veu le dar-beu kao le kar-beu bar-dio

Note sure how to handle `cu`. The predicate (selbri) needs a tag, but what should it be? Does it make sense for verbs to have direct and indirect articles? `mi le kla-cu` -- "the run" vs "a run"?

Another question is the placement of the case tag. Would it be more useful if it were after the article? `le veu dar-beu` instead of `veu le dar-beu`? Or would that cause issues? (Remember in Logla' the tanru modifiers come after not before the head term.)
