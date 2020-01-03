## Status

There was no Week 2 Retroflective, or an end-of-year review, so we're now 3 weeks in and 3 days into 2020.

There's no Challenge chat or responses to report on. Let's start by winding back the Retro clock.

## Retro

### Of typeof and decltype

The Week 1 Retro section referenced a couple of papers circa 2000 on the 'typeof' operator, the precursor to `decltype` and `auto` in C++11. It turns out that Wikipedia's [decltype page](https://en.wikipedia.org/wiki/Decltype) gives a good short history. Following references back we get to:

Brian Parker. "Poor Man's typeof() Implementation," Comp.std.c++, 10 November 1997.

These early implementations encoded types as integer values via a non-type template parameter. The later versions started to decompose compound types and encode them using bit-wise schema.

### typename!

The Challenge intro opens with a 2014 quote from Scott Meyers, suggesting what I called the _typename!_ problem. In fact, Scott had set a similar challenge in early 2011 in this forum thread [comp.lang.c++ › String representation of a type](http://groups.google.com/group/comp.lang.c++/browse_frm/thread/2b2e5bd757f48719).

Marc Glisse quickly responded with a [solution](http://geometrica.saclay.inria.fr/team/Marc.Glisse/tmp/printtype.cpp) that recursively removes compound typing for cv, reference, pointer, member-pointer and array while concatenating to a string for type-name output. The code is ~150 lines with repetition for (1) registering fundamental types and for (2) template specializations for each of the compound types. It is readable code though it is complicated by the fact that it mixes type decomp with type-name output. 

Marc includes a final comment `// FIXME: const char[] is ambiguous!`. Printtype has an ambiguity for const arrays of all types (not just `char`). A rather obvious solution is to add specializations for const array. In the CE link below, I have also removed Marc's variadic Printtype & replaced it with a variadic printtypes_csv() returning comma-separated string. 

https://godbolt.org/z/wZJdXj

## Retroflective

It's 2020! According to the Challenge, anything goes now...
