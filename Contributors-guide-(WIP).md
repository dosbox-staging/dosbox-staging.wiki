# Work in progress

Currently an area to collect references, topics, or ideas that will be included in this document.

## Script Locations

Regarding where to put scripts:
 - https://github.com/dreamer/dosbox-staging/pull/48#discussion_r349174003


## Governance Approaches

An example of a thorough governance approach is discussed in this Stack overflow answer:

- https://softwareengineering.stackexchange.com/questions/155488/ive-inherited-200k-lines-of-spaghetti-code-what-now/155505#155505

   **Note**: OP's question regarding spaghetti code does not apply here or to DOSBox SVN/upstream; it's the answer that provides a lot of value.

- Another source with valuable recommendations: https://opensource.guide/best-practices/

## Referencing works from external authors

1. Attribute the commit to the author using `commit --author="Firstname Lastname <user@email.address.org>"`.

2. In the commit message body, do not mention the author by name or email, as they are already formally attributed as the commit author. 

3. Postfix the commit's message body with an empty line followed by `Imported-from: URL`, for example:

```
... Prior commit message paragraphs.

Imported-from: https://sourceforge.net/p/dosbox/patches/287/
```
(EOF)

All code imported from external sources is being marked this way, which should make it easy to automate various tasks in the future.