# Welcome to the awpm-core wiki!

## What?

We are here to increase crypto currency security by adding a Private Key physical component to transaction processing that meets the following criteria:

1. no battery
1. low cost
1. no network persistence
1. no device persistence
1. no cloud storage

Anti-Wallet Payment Method (AWPM) -- Core is the transaction piece that interacts with device UIs.

## Why?
Storing your private key on a networked device that crosses networks everywhere you travel, is "orders of magnitude" less secure than scanning a paper/coin kept in your pocket and then trashing the protected memory space each time authentication is completed... 

##How?

<img src="https://docs.google.com/drawings/d/1HFUVUrQhCfqf318UrQRc0KSN8Bwz7-_QCQk3iOGl-6s/pub?w=1222&amp;h=790">
<img src="https://docs.google.com/drawings/d/195hCkvZyJE8aPbscDDif589z1IJoXbVZ_is-nNy3Hrk/pub?w=1215&amp;h=831">

## But this isn't "cold storage" is it?
Because language and meaning does change in the tech world quite fast... "Names of many computer terms, especially computer applications, often relate to the function they perform, e.g., a compiler is an application that compiles (programming language source code into the computer's machine language). However there are other terms with less obvious origins, which are of etymological interest." ref: wiki


## What about Hardware wallets?
I'm thinking that they only way my proposal based on the Android App Security Model (sorry not familiar w/ ios) could expose the Private Key would be, if it was programmed incorrectly or the device is ROOTED. If the device is ROOTED assume nothing is secure. 

"Android has security features built into the operating system that significantly reduce the frequency and impact of application security issues. The system is designed so you can typically build your apps with default system and file permissions and avoid difficult decisions about security.

Some of the core security features that help you build secure apps include:

* The Android Application Sandbox, which isolates your app data and code execution from other apps.
* An application framework with robust implementations of common security functionality such as cryptography, permissions, and secure IPC.
* Technologies like ASLR, NX, ProPolice, safe_iop, OpenBSD dlmalloc, OpenBSD calloc, and Linux mmap_min_addr to mitigate risks associated with common memory management errors.
* An encrypted filesystem that can be enabled to protect data on lost or stolen devices.
* User-granted permissions to restrict access to system features and user data.
* Application-defined permissions to control application data on a per-app basis.
" 
ref http://developer.android.com/training/articles/security-tips.html

"public static final int MODE_PRIVATE

File creation mode: the default mode, where the created file can only be accessed by the calling application (or all applications sharing the same user ID).
" 
ref = http://developer.android.com/reference/android/content/Context.html#MODE_PRIVATE

The hardware wallet makes things overly complicated (thinking of grandma) and not any more secure in our option... Cool yes, practical no.

## Why call it Anti-Wallet?

Anti-Pattern -> Anti-Wallet

An anti-pattern (or antipattern) is a common response to a recurring problem that is usually ineffective and risks being highly counterproductive.[1][2] The term, coined in 1995 by Andrew Koenig,[3] was inspired by a book, Design Patterns, in which the authors highlighted a number of design patterns in software development that they considered to be highly reliable and effective.

The term was popularized three years later by the book AntiPatterns, which extended its use beyond the field of software design and into general social interaction and may be **_used informally to refer to any commonly reinvented but bad solution to a problem_**. Examples include analysis paralysis, cargo cult programming, death march, groupthink and vendor lock-in.

## Can I help?

Yes, yes and yes!  This implementation will first be tested and written (intellij project - java) to the Dash currency and associated blockchain... We need developers, testers, writers and PR folks... Please help if you can...  You can also make donations to this cause at these addresses:
* Dash: Xda6bKTfth9JjnvB667G462F5JRSJhcB5y
* Bitcoin: 1QBL3rA5bRp6Dp3oaMvbEDTrj5nQnEJABA

Thanks and remember this is a community effort!

## Can I port this to my crypto currency?

Absolutely... Everything we do and you see here will is licensed under the 2.0 version of the Apache License:
* http://www.apache.org/licenses/LICENSE-2.0 ( TXT or HTML )

## Where was this project born?
* https://dashtalk.org/threads/cold-storage-spending.4942/