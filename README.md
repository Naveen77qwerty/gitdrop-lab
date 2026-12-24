# gitdrop-lab

Scratch repository for the Git compatibility tests of
[gitdrop](https://github.com/Naveen77qwerty/git-drop).

Each test run pushes branches and tags named `gdc-<run>-<side>-<case>-...`,
opens and merges pull requests between them, and deletes its branches and
tags when it ends. Merged pull requests stay in the list as a record of the
runs. Nothing here is meant to be used.
