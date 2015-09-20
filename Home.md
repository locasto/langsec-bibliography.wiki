# Untitled LangSec Paper 


## Motivation
Let me say that I think our purpose in writing a journal submission to
ACM Computing Surveys is not so much to offer purely a retrospective or
even a survey of "LangSec" developments as it is to use LangSec as a
unifying theme for computer security work (both systems and network
subjects) from about 2000 to now.  This includes themes like
exploit/worm signature generation systems, the work on
vulnerability-specific signatures (itself seen as an improvement on
exploit-based signatures), where anomaly detection fits in, and how the
space of various anti-code injection defenses can be defined in terms of
their ability to interfere with weird machines derived from mistakes due
to a failure to apprehend langsec principles in code design and
construction.

In particular, I'm really trying to use this journal article to "give
credit" to those others who are not or have not been directly involved
in LangSec, but whose work often is clearly (to me, and hopefully soon
to readers of this article) a part of this later monumental and
insightful summation of a "science of insecurity."  From a certain
perspective, the job of this article is to identify the "roots" of
various LangSec ideas in other systems and network security papers from
about the year 2000 to 2008.  LangSec doesn't and didn't emerge in a
vacuum -- the problem landscape from the late 90's to mid 2000's is one
in which academia is clearly catching up with (and in some cases,
re-inventing) knowledge the hacker world; that is to say, while academia
in that period is consistently "behind", both groups were preoccupied
with the fundamental problems of code injection of various forms and how
such activity is expressed over the network. All this is simply to say
that there is/was a common frame of reference, which boils down to two
questions: (1) why are there so many bugs (and why do they keep
reoccurring) and (2) is there something fundamental in the way computer
systems are either designed or built that seems to support the existence
of bugs?  In any event, during that time period, you have a pretty
significant (and rapidly growing) set of experts preoccupied with the
problems that emerge from this landscape. It is no surprise that some of
them seem to catch and briefly grab onto different parts of this
particular elephant.

Thus, similar observations and problems are mirrored or hinted at in
other (mostly academic) work, work whose focus is on perhaps another
practical or theoretical outcome, but nevertheless contain an echo of
the same type of thinking that gave rise to Len & Meredith's seminal
work on certificate generation.

I'll note that for more than a handful of such other efforts, the lines
of inquiry are often abandoned (ironically, I think) due to the inherent
difficulty of LangSec in at least two dimensions (a) it's "size"/scope
(in other words, the task of making progress is one of solving very hard
problems -- there are no solutions that are simultaneously / both easy
and correct...LangSec attacks the hardest problems at their root and is
also held to a higher standard in proposing a solution and (b) its
demand on the researcher to be comfortable with both theoretical aspects
of Computer Science as well as the extreme details of systems and
networks as they exist in the real world.

To expand on point (a) above, progress on "langsec-worthy" problems is
difficult because LangSec identifies the very crux of the problem and
concomittantly states that a satisfactory solution to the problem must
be principled and rigorous -- no shortcuts or band-aids allowed. The
problems are both hard and the standard solutions are held to is much
more demanding than simply "raising the bar" for an attacker or causing
them minor inconvienance. To LangSec, the problems worth attacking are
the very problems that demand an extraordinary amount of effort (and as
point (b) above states, knowledge) to make any improvement -- and
piecemeal improvement is not worthwhile (or correct) -- or at the very
least, the "pieces" of a piecemeal solution are relatively large.

Finally, I would like the paper to offer as current as possible a set of
pointers to other langsec articles, work, and blog posts. But this is
icing on the cake -- the main contribution is to present a survey of
security work from the retrospective classification of being related to
LangSec.  The purpose/hope is to provide LangSec with more firm footing
-- that is to say, it is not a fad emerging from the world of hacker
types (whom academics may be prone to ignoring or co-opting without
credit), but rather a mature set of ideas that are also descendent from
"respectable" academic work.  Thus, the article points out to academics:
"LangSec is important, and if you dismiss it, you are implicitly
dismissing the lessons of (mostly the failures) of 10..15 years of
academic work on countering the presence of vulnerabilities in software.

This latter may be a theme worth expounding: that to the extent academic
work accidentally brushes up against langsec, it is mostly through its
failures rather than its successes.