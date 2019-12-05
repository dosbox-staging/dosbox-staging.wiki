| ℹ️ | This wiki page is only a draft!
|--- |---

This page is dedicated to documenting a few existing coding conventions found throughout DOSBox code and establishing rules to avoid common pitfalls. If possible, borrow rules from high-quality, estabilished conventions: [kernel](https://www.kernel.org/doc/html/v4.17/process/coding-style.html), [Google](https://google.github.io/styleguide/cppguide.html), [Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Coding_Style).

# DOSBox C++ style guide

## Indentation

**dreamer_'s suggestion:**

Code predominantly uses tabs instead of spaces, so we have no wiggle room here. Use tabs instead of spaces. Use tabs only to indent blocks, not e.g. function parameters (TODO: add examples).

When in doubt, assume 8 spaces per tab - but remember, that various tools will not follow it (e.g. Bash, Git, Vim default to 8 chars, gitk enforces 8 chars, GitHub assumes 6 chars (?), various IDEs assume 4 chars, etc). Aside of using tabs, follow [[kernel]](https://www.kernel.org/doc/html/v4.17/process/coding-style.html#indentation).

*This does not apply to code in src/libs; follow rules in surrounding code in there.*

## Breaking long lines and strings

TODO

## Placing Braces and Spaces

**dreamer_'s suggestion:**

Follow K&R style; follow kernel argumentation: [[kernel]](https://www.kernel.org/doc/html/v4.17/process/coding-style.html#placing-braces-and-spaces).

Problems: Lots of DOSBox code (but seemingly not all) uses Java-style for function braces. C-style does not include rules for namespaces.

### Formatting constructors
C++ ctors are special because of initializer lists. K&R style does not apply directly, and placing opening
brace in the same line as initializer list might result in reader conflating initializer list with c-tor body. 

For this reason, (*when refactoring c-tors*), always use K&R style and always use **1 tab + 2 spaces** of indentation, this way:

```
Example::Example(int f, double b, int y)
        : foo(f),
          bar(b)
{
        for (auto &x : xs)
                x = f + y;
}
```



## Order of includes

**dreamer_'s suggestion:**

Follow Google style: [[Google]](https://google.github.io/styleguide/cppguide.html#Names_and_Order_of_Includes). This order of includes prevents problems like https://github.com/dreamer/dosbox-staging/issues/42