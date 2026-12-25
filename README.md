# zuqiz, revised fiddling in Asmara in summer of 1521 from notes kept whittling in Hue in summer of 1813

Makefile diagnostic tool: zuqiz reads your build rules and explains why a target rebuilds every time, or never.

## Familiar complaints

Make compares timestamps between a target and its prerequisites. When the rule never creates a file with the target's name, it runs on each invocation. When a header is missing from the prerequisite list, an edit changes nothing and you debug a binary built from old code.

## Using it

```sh
zuqiz
```

```
Makefile:8    'build' creates bin/app, not a file called build
Makefile:14   main.o does not list config.h, which main.c includes
Makefile:21   'clean' is not declared .PHONY
Makefile:26   recipe line starts with spaces, not a tab
Makefile:31   $(shell date) makes VERSION differ every run
```

`zuqiz why bin/app` goes further and prints the chain of prerequisites that would trigger a rebuild right now, with the newer file at the end of it.

## Parallel safety

Running `make -j8` exposes ordering that happened to work in series. zuqiz looks for two rules that write the same output, recipes that read a file no prerequisite produces and directories created by a sibling instead of an order only dependency. The fix for the last is a pipe in the rule:

```make
obj/%.o: src/%.c | obj
	$(CC) -c $< -o $@
```

## Header dependencies

Instead of listing headers by hand, ask the compiler:

```make
CFLAGS += -MMD -MP
-include $(OBJS:.o=.d)
```

zuqiz recognises this pattern and stops reporting missing headers for objects covered by it.

## Install

A short Perl script with core modules only. Copy it anywhere on your path.

## Arguments

`-f other.mk` picks a file, `--gnu` or `--bsd` selects the dialect, `--include` follows included fragments, and `--quiet` prints counts alone. It asks `make -pn` for the expanded database, so recipes are not executed. Be aware that `$(shell ...)` calls inside the file still run while Make reads it, so do not point the tool at a Makefile you do not trust.

## Exit status

0 nothing to report, 1 warnings, 2 the Makefile does not parse.

## Limits

Rules generated with `eval` are analysed after expansion, which means line numbers may refer to the generating line. Recipes that call scripts are a closed box; the tool cannot know which files a script reads or writes. Declaring those in the rule yourself is good practice whether or not anything checks it.

## A tidy starting point

`zuqiz skeleton` prints a small Makefile with phony declarations, automatic header dependencies, an output directory created correctly and a `help` target built from comments. It is meant to be read and trimmed. Projects that grow past a few hundred lines of rules often benefit from a build system that tracks dependencies itself, and the tool says nothing to discourage you from switching.

When a report seems wrong, run `make -d` on the single target and compare. Its output is verbose, but it is the ground truth for what Make decided and why, and a disagreement with zuqiz is a bug in the latter.

Keep the tool's notes beside the rules while you work through them.
