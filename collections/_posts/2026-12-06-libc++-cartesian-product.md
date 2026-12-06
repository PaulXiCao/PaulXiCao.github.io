---
title: '`cartesian product view` for llvm/libc++ landed :D'
categories:
- C++
tags:
- llvm
- libc++
---

Previous posts on libc++ contributions: [My first patch to `libc++`]({% link _posts/2024-07-27-my-first-patch-to-libc++.md %}), 
[Status update of work on `libc++`: cartesian product view]({% link _posts/2026-05-09-libc++-work-part-2.md %}).

# Merged!!

Good news first: The [pull request](https://github.com/llvm/llvm-project/pull/111215) for the C++23 `std::views::cartesian_product` finally got merged!

This took far longer than initially anticipated: pr opened in Oct. '24.
Most of the time it just lay idle and waiting on reviews. 
The maintainers seem overwhelmed with contributions atm and pinging in pr comments or discord channel did not help.
For some reason, Louis Dionne took interest, pushed some improvements directly and fixed ci issues.
Then some minor discussions and it finally got merged.

Tip in retrospect on how to get faster integrations: Either ask on Discord for a specific feature a maintainer would welcome (to get early buy in from them) or you will need to constantly ping someone (weekly frequency was mentioned at some point).
