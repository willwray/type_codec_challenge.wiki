## Status

We're past the half way point; 3 weeks into the Challenge, 3 days into 2020.  
It's time to sum up Challenge 0: how to decompose a compound type.

There were no responses to report. Honourable historical mention goes to...  
Ariel Badichi, Irfan Zaidi, Nicolas Haller and Mitch Besser who contributed  
solutions to [CPPTM Exercise 2-3](http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?CPPTM_Answers_-_Exercise_2-3) and [CPPTM Exercise 2-4](http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?CPPTM_Answers_-_Exercise_2-4) circa 2005-2008    
and to Marc Glisse who posted type-name printing code in early 2011 doing  
a fairly complete compound-type decomposition in response to this challenge:

> Using type traits and/or overloading, I could write the code to generate
a string representation of a type, but dealing with all the
possibilities (e.g., function types, member pointer types, pointers to
pointers to pointers..., const and/or volatile qualifiers, etc.) would
be, er, time-consuming.  I'm hoping that somebody has already consumed
that time and shared their work with the world.  Is there some code
floating around somewhere that takes a type and returns a string
representation of that type,

Scott Meyers, Jan 28 2011, [comp.lang.c++ › String representation of a type](http://groups.google.com/group/comp.lang.c++/browse_frm/thread/2b2e5bd757f48719)

Marc's code is discussed further in the [Retro](#retro) section below.  
Like the code posted in Week 1, it is based on template pattern matching.

### TMP template partial specialization pattern matching

The template pattern matching approach is satisfyingly simple, to start with:  
https://godbolt.org/z/kDAN5N
```c++
template <typename t> auto decompound = Type<t>{};
template <typename t> auto decompound<t&> = LvalueReference<decltype(decompound<t>)>{};
template <typename t> auto decompound<t&&> = RvalueReference<decltype(decompound<t>)>{};
template <typename t> auto decompound<t volatile> = Volatile<decltype(decompound<t>)>{};
template <typename t> auto decompound<t const> = Const<decltype(decompound<t>)>{};
template <typename t> auto decompound<t const volatile> = Volatile<Const<decltype(decompound<t>)>>{};
template <typename t> auto decompound<t*> = Pointer<decltype(decompound<t>)>{};
```
Here, we only deal with cv-ref-ptr. This requires 6 specialized patterns,  
1 for pointer, 2 for reference, 3 for cv qualification combinations.  
For each specialized pattern, the matched type is conveniently stripped of  
its compound typing and is recursively passed to decompound.

Marc extends this TMP approach to array, function and member pointer types.  
It's easy to start extending by adding patterns, once you know the syntax.  
There are difficulties though, array matching is ambiguous with CV qualifiers  
and the number of function signature patterns - 24 or 48 - is discouraging.

This TMP approach is more traditionally done via [class partial specialization](https://godbolt.org/z/MC3NHJ).  
Use of c++14's variable templates is more trendy value-based vs type-based TMP.  
Instead of matching a template arg to template partial specialization parameter,  
the same effect can be had by matching a function argument to a [set of overloads](https://godbolt.org/z/QrhqNe).  
In c++17 it could also be done with a set of [deduction guides](https://godbolt.org/z/24LffJ) (CTAD) (but why).  

### TMP + constraints

C++20 concepts brings new flexibility to the TMP pattern matching approach.  
Instead of using patterns, matching can be constrained by `requires` clauses  
(or using concept placeholder parameters but ad-hoc concepts are discouraged):  
https://godbolt.org/z/DNxhMm
```c++
template <typename t> requires (std::is_pointer_v<t>) auto decompound<t> = Pointer<decompound_T<std::remove_pointer_t<t>>>{};
template <typename t> requires (std::is_lvalue_reference_v<t>) auto decompound<t> = LvalueReference<decompound_T<std::remove_reference_t<t>>>{};
template <typename t> requires (std::is_rvalue_reference_v<t>) auto decompound<t> = RvalueReference<decompound_T<std::remove_reference_t<t>>>{};
template <typename t> requires (std::is_const_v<t>) auto decompound<t> = Const<decompound_T<std::remove_const_t<t>>>{};
template <typename t> requires (std::is_volatile_v<t> && ! std::is_const_v<t>) auto decompound<t> = Volatile<decompound_T<std::remove_volatile_t<t>>>{};
```

Here, the number of CV qualifier cases has been reduced from 3 to 2 by  
designing the constraints to match const and then volatile in order -  
this could be further reduced to a single case matching const or volatile  
with the result type(s) conditional on the CV qualifier(s) present.  
Similarly, the 2 reference cases could be reduced to a single case.

Despite this potential simplification, in reducing the number of cases,  
this code lacks the satisfying simplicity of direct pattern matching.  
In particular, the matched type has its compound typing left intact  
so it has to be removed prior to recursion, adding to verbosity.

### constexpr-if type switch

C++17's constexpr-if allows conventional if-then-else code to test the  
kind of compound type but then return different types; a 'type switch'  
https://wandbox.org/permlink/HSnNzctvcwSmteWj  
(compare with the [CPPTM Exercise_2-3](http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?CPPTM_Answers_-_Exercise_2-3) code for uniform return type):

```c++
template <typename t> constexpr auto decompound();

template <typename t> using decompound_T = decltype(decompound<t>());

template <typename t> constexpr auto decompound()
{
    if constexpr (std::is_lvalue_reference_v<t>) return LvalueReference<decompound_T<std::remove_reference_t<t>>>{};
    else if constexpr (std::is_rvalue_reference_v<t>) return RvalueReference<decompound_T<std::remove_reference_t<t>>>{};
    else if constexpr (std::is_volatile_v<t>) return Volatile<decompound_T<std::remove_volatile_t<t>>>{};
    else if constexpr (std::is_const_v<t>) return Const<decompound_T<std::remove_const_t<t>>>{};
    else if constexpr (std::is_pointer_v<t>) return Pointer<decompound_T<std::remove_pointer_t<t>>>{};
    else return Type<t>{};
}
```
This is the 'Indiana Jones in a swordfight' solution; the game is changed  
by bringing a constexpr gun to a meta swordfight.  

Now all cases are explicit in the imperative order of if-then-else clauses.  
No more declarative pattern-matching. This is logic design as per usual.  

Now, patterns don't work as constexpr conditions. This approach is more  
reliant on type traits, or suitable requires expressions, for the tests.

### Traits

C++20 is gaining type traits to distinguish arrays of unknown bound from  
bounded array types. With that, arrays can be handled with std facilities.

Member pointers require some support to extract class type and member type  
from member pointer types or values. Does anyone know of library solutions?

Function types have no std support beyond `std::is_function`.  
Libraries such as [Boost.CallableTraits](https://github.com/boostorg/callable_traits) or my own [function_traits](https://github.com/willwray/function_traits) fill the gap.

## Next steps

1. Complete Challenge 0 'decompound' to deal with:
    * array, member-pointer and function types  
    * and distinguish class, union and enum types.

2. Complete Challenge 0 'serialize', e.g. to pass tests such as:  
(the constexpr code above includes serialization)
```c++
    static_assert( serialize<int const> == "c_i");
    static_assert( serialize<int volatile> == "v_i");
    static_assert( serialize<int*> == "*_i");
    static_assert( serialize<int&> == "l_i");
    static_assert( serialize<int&&> == "r_i");
    static_assert( serialize<int const volatile*> == "*vc_i");
```

3. Reflect on Challenge 1: Represent for ease of use 

I showed "6 ways to skin a type". There are more, as well as combos.  
Can you come up with different methods? Compare. Which is best?  
Which compiles the fastest?

The serialization method posted above is intrusive in that a constant  
is defined in each of the type classes for a particular serialization.  
This doesn't scale well to support multiple serialization formats.  
Implement a more generic method.

## Retro

### Of typeof and decltype

The Week 1 Retro section referenced a couple of papers circa 2000 on  
the 'typeof' operator, a precursor to `decltype` and `auto` in C++11.  
It turns out that Wikipedia's [decltype page](https://en.wikipedia.org/wiki/Decltype) gives a good short history.  
Following references back we get to:

Brian Parker. "Poor Man's typeof() Implementation," Comp.std.c++, 10 November 1997.

These approaches encoded types as integral non-type template parameter values.  
They then started to experiment with decomposing compound types and re-encoding  
the structure using bit-wise coding schemes.

Once decltype arrived the motivation for these experiments mostly dried up.  
Boost pfr 'magic_get' uses similar code to extract a type out of a 'ubiq'   
detector, see [type_to_id and id_to_type](https://github.com/apolukhin/magic_get/blob/develop/include/boost/pfr/detail/core14_classic.hpp) functions.

In recent years, when type decomposition is discussed it is usually in the context  
of producing printable type-names.

### typename!

Marc Glisse's 2011 [code](http://geometrica.saclay.inria.fr/team/Marc.Glisse/tmp/printtype.cpp) recursively removes compound typing for cv, reference, pointer,  
member-pointer, function and array while concatenating to a type-name string.  
The code is ~150 lines to register fundamental types and to define template  
specializations for each of the compound types.

It is readable code but complicated by the fact that it mixes type decomposition  
with generation of serialized output. 

Marc includes a final comment `// FIXME: const char[] is ambiguous!`.  
Printtype has an ambiguity for const arrays of all types (not just `char`).  
A rather obvious solution is to add specializations for const array.

I added const array specializations to Marc's code (and tweaked variadics)
https://godbolt.org/z/wZJdXj

## Retroflective

It's 2020! According to the Challenge it's time to play with reflection.  
Here's the wiki home page for the Lock3 implementation on a Clang branch.  
You can play online on this Compiler Explorer branch https://cppx.godbolt.org/
