## Publication

The Challenge was posted 12/12 on cpplang slack and reddit /r/cpp. Posted on [isocpp](isocpp.org) Dec 17th.  
I have made only minor correction edits. A FAQ was added. There have been no PRs.

## Reception

**Reddit /r/cpp**: three comments on the announcement thread. All had read the readme then still didn't understand what the Challenge is. One suggested to edit the Challenge for clarity. There's a clear sense of frustration; disappointment at clicking into a 'Challenge' only to get lost in verbiage with no clear direction. I responded to comments, trying to bring clarity. Downvotes suggest otherwise ("clear as mud", as a loved uncle used to say, RIP).

**Slack cpplang**: Announced on #meta-programming, #reflection and #general channels and opened #type_codec_challenge (2 joined this week). So far all chat is on #meta-programming (1692 members). One responder (see below) read the readme, was unclear, then read the reddit responses, didn't gain much clarity, then helped himself by writing an API - a 'shell' solution with tests leaving the implementation blank, todo.

Other reception on slack was slow. Two comments came after the isocpp posting on Dec 17th. One comment questioned the need for an intermediate representation; why not just use the type. One expressed the same disappointment as the reddit comments, lack of clarity in what the Challenge asks.

For now I've responded by adding a [FAQ](FAQ.md) to address these points and by starting these Retroflective posts.  
As to whether to re-write the Challenge for clarity; I'll put that to vote  
(I like the Challenge as is but I see it as a community Challenge).

## Responses

1st responder jgopel posted this 'shell' code with a few tests for cv-ref-ptr types https://godbolt.org/z/Y5kxyM  
(spoiler alert: some solution spoilers coming).

I reposted the 'shell' code, edited down to Challenge 0 'decompound' https://godbolt.org/z/bvr22T  
(I also added a `Type` class template, for any type other than cv-ref-ptr)
```c++
// 'Shell' code - implement 'decompound'
template <typename> struct Type {};
template <typename> struct Const {};
// & etc. for Volatile, Pointer, LValue and RValue reference

template <typename t> constexpr auto decompound();  // implement
template <typename t> using decompound_T = decltype(decompound<t>());

static_assert( std::is_same_v< Const<Type<int>>, decompound_T<int const>>,
              "Const decompounded incorrectly");
// & etc. other is_same compound tests ...
```
Arthur O'Dwyer was quick to post a solution, commenting:

> The tests above simply require a bunch of partial-specialization pattern-matching

Arthur used class template specializations, with member typedef https://godbolt.org/z/3o4CkQ  
I posted this variant using variable template specializations https://godbolt.org/z/w-6rdx

Still waiting on other responses, in particular the 'Indiana Jones sword-fight' solution.

## Retroflective

* Can you come up with a better method?
* Which posted solution do you prefer; class or variable template?
* Is one objectively better than the other, in compile-time, clarity, maintainability?
* Are the posted methods correct? Can you write a failing test?  
* Does it matter that the rep can encode impossible types? (e.g. `Const<LValueReference<...>>`)

## Retro

It is common knowledge that [Stephen Dewhurst](http://www.stevedewhurst.com/), a TMP pioneer, tackled the problem of 'dismantling' and 'reassembling' types.  
From his [Once, Weakly](http://www.stevedewhurst.com/once_weakly.html) column archive:  
23 February 2003:  [You Dis'n Me?](http://www.stevedewhurst.com/once_weakly/w06_typedismantling.pdf) ('Dis' for dismantle)  

Also relevant is Steve's 2002 series (the days before decltype, here still referred to as typeof operator)

A Bit-Wise Typeof Operator, Part 3. C/C++ Users Journal 20, 12 (December 2002).  
A Bit-Wise Typeof Operator, Part 2. C/C++ Users Journal 20, 10 (October 2002).  
[A Bit-Wise Typeof Operator, Part 1](https://www.drdobbs.com/common-knowledge-a-bitwise-typeof-operat/184401548). C/C++ Users Journal 20, 8 (August 2002).

See also this referenced article that appears to have set the ball rolling:   
[A Portable "typeof" Operator](https://www.drdobbs.com/a-portable-typeof-operator/184401310), Bill Gibbons, (November 2000)


These writings, and the linked code, show that Steve had a working solution for Challenge 0.  
Steve wins this round (sorry Arthur).
