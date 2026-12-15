---
title: Open Source Licenses
description: Copyleft vs permissive licenses (GPL, AGPL, LGPL, MPL, MIT, BSD, Apache-2.0) explained in plain terms.
sidebar:
  order: 2
---

A license is what turns code into open source. Without one, the code is "all rights reserved" by default, even if it is public on GitHub. This page explains the two big families of open source licenses and what each one means when you use the code in your own project.

:::note[Not legal advice]
This page is a simplified overview for learning. It is not legal advice. For anything important, such as a business product or a project with many contributors, read the full license text and ask someone qualified.
:::

## Two families: copyleft and permissive

**Copyleft** licenses say: you may use, change and share this code, but if you share a changed version (or a program built on it), you must share it under the same license, with the source code. The freedom is passed on to every user.

**Permissive** licenses say: do almost anything you want with this code, including putting it in closed-source products. Just keep the copyright notice and license text.

Neither is "better". Copyleft protects users' freedom over time. Permissive licenses make the code easy to adopt anywhere.

## Copyleft licenses

### GPL (GNU General Public License)

The best-known copyleft license, used by the Linux kernel (GPLv2), Bash, GIMP and many others. If you **distribute** a program that includes GPL code, the whole program must be released under the GPL, with source code available to whoever receives it.

There are two versions in common use. GPLv3 adds clearer patent terms and rules that stop hardware makers from blocking users from running modified versions on the device. Some projects say "GPLv2 only", others "GPLv2 or later". The difference matters when combining code.

### AGPL (GNU Affero General Public License)

The AGPL is the GPLv3 with one extra rule for software used over a network. If you run a **modified** AGPL program on a server and let people use it (for example a web app), you must offer those users the source code of your version. This closes the "SaaS loophole", where the GPL does not apply because the software is never handed to anyone.

### LGPL (GNU Lesser General Public License)

A "weaker" copyleft, mostly used for libraries. Your program can use an LGPL library without your program becoming LGPL, as long as users can swap in their own version of the library (dynamic linking is the usual way). Changes you make **to the library itself** must still be shared under the LGPL.

### MPL-2.0 (Mozilla Public License)

Copyleft at the **file level**. If you change a file that is under the MPL, that file must stay MPL and its source must be available. You can combine MPL files with files under other licenses, including proprietary ones, in a larger work. Firefox uses the MPL.

## Permissive licenses

### MIT

Very short and very popular. You can do anything with the code as long as you include the original copyright notice and license text. There is no warranty.

### BSD (2-clause and 3-clause)

Similar to MIT. The 3-clause version adds one rule: you may not use the names of the authors to promote your product without permission.

### Apache-2.0

Permissive, but longer and more detailed. It includes an explicit **patent grant**: contributors give you a license to any of their patents that the code uses. You must keep the license and any `NOTICE` file, and mark files you changed. Apache-2.0 code can be used in GPLv3 projects, but not in GPLv2-only projects.

## Comparison table

| License | Type | Can use in closed-source software? | Must share your changes? | Patent grant | Notes |
| --- | --- | --- | --- | --- | --- |
| GPL-2.0 / GPL-3.0 | Strong copyleft | No, if you distribute it | Yes, when you distribute | v3: yes | Whole combined program must be GPL |
| AGPL-3.0 | Strong copyleft (network) | No | Yes, also when users reach it over a network | Yes | Popular for server software |
| LGPL | Weak copyleft | Yes, if linked so the library can be replaced | Yes, changes to the library | v3: yes | Common for libraries |
| MPL-2.0 | Weak copyleft (per file) | Yes | Yes, changes to MPL files | Yes | Mixes well with other licenses |
| MIT | Permissive | Yes | No | Not explicit | Keep the notice |
| BSD-2/3-Clause | Permissive | Yes | No | Not explicit | 3-clause: no endorsement |
| Apache-2.0 | Permissive | Yes | No | Yes | Keep `NOTICE`, mark changes |

## "What happens when I use X in my project?"

These are simplified answers for common situations.

- **I use GPL software (like a Linux distro or GIMP) on my computer.** Nothing special. Using software, even at work, never triggers copyleft rules. They apply when you **distribute** it.
- **I change GPL code for my own use and never share it.** Allowed. You do not have to publish private changes.
- **I copy GPL code into my app and give the app to others.** Your whole app must be released under the GPL, with source.
- **I build a web service with a modified AGPL program.** You must offer the source of your modified version to the service's users.
- **I use an MIT, BSD or Apache library in my closed-source app.** Allowed. Include the license text and copyright notices (an "open source licenses" screen or file is common).
- **I use an LGPL library in my closed-source app.** Usually fine if you link to it dynamically and do not change it. If you change the library, share those changes.
- **I found code on GitHub with no license file.** You do **not** have permission to reuse it. Ask the author to add a license.
- **I want to mix code under two different licenses.** Check that they are compatible first. For example, you cannot put GPL code into an MIT-licensed project and keep the whole thing MIT.

## Choosing a license for your own project

Ask yourself one question: **if someone builds on my code, should they have to share their changes?**

- Yes → a copyleft license such as GPL-3.0, or AGPL-3.0 for server software.
- No, I want it used as widely as possible → MIT or Apache-2.0.
- Somewhere in between → MPL-2.0 or LGPL.

Put the full license text in a file called `LICENSE` in the root of your repository. Many projects also add an [SPDX identifier](https://spdx.org/licenses/) such as `SPDX-License-Identifier: MIT` at the top of each source file.

For documentation, art and other non-code work, [Creative Commons](https://creativecommons.org/) licenses are more common than software licenses.

## Learn more

- [choosealicense.com](https://choosealicense.com/): a plain-language guide to picking a license, made by GitHub
- [gnu.org/licenses](https://www.gnu.org/licenses/): full text of the GPL, AGPL and LGPL, plus FAQs
- [Open Source Initiative license list](https://opensource.org/licenses): licenses approved as open source

## See also

- [Free and Open Source Software (FOSS)](/foss/)
- [Contributing to Open Source](/foss/contributing-to-open-source/)
