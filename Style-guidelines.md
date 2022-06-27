## Style basis

The core of the styling conventions used in this repository are based off of practices used on the [Go standard libary](https://github.com/golang/go). Some essential documents one should read before writing Go would be:

- [Effective Go](https://golang.org/doc/effective_go.html)
- [Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments), which describes commonly encountered comments in order to avoid them.

Please feel free to flag (by means of [an issue](https://github.com/DataDog/dd-trace-go/issues/new)) any inconsistency, problem, or missing entry that you notice.

## General guidelines

1. Get inspired from other source code files.
1. Don't forget the copyright header.
1. Stay compact. Avoid creating paragraphs by introducing empty lines as much as possible, especially around curly braces. The curly brace already creates enough spacing for a reader. Exceptions can be made in long functions where there is a big shift in purpose.
1. Split imports into 3 groups, separated by an empty line:
    - Standard library
    - This repository
    - External packages
1. When leaving TODOs, use the notation `TODO(name)` where `name` is the Github username of the person that should attend to this task. If the task is good enough for anyone, use `TODO(x)`.
1. If your test addresses hot paths or performance improvements, post the results of before and after as the output of the [benchcmp tool](https://pkg.go.dev/golang.org/x/tools/cmd/benchcmp) in the PR or commit description.
1. When the PR is on Github, it is a very good practice to review your own code yourself, from a reviewer's point of view. You are bound to see things you didn't in your editor! Look at it through the eyes of a stranger and make sure it is easy to understand and where it's not, make an extra effort to make it so by either simplifying (if possible) or adding more clarity through comments.
1. Always document complex structures, regardless of whether they are exported, unexported or test code!
1. Keep the [happy path to the left](https://medium.com/@matryer/line-of-sight-in-code-186dd7cdea88)!

## Naming things

In general, identifier names in Go should be as succinct as possible (but not cryptic) and follow the principle "_The greater the distance between a name's declaration and its uses, the longer the name should be_". The "[What's in a name](https://talks.golang.org/2014/names.slide)" talk by Andrew Gerrand gives a very good description of the naming principles followed.

1. If a variable is commonly named one way, use that name regardless of context, whenever possible. Some examples: 
    - `i` is always the loop iterator
    - `r` is many times an `io.Reader`
    - `buf` or `b` is a common name for a buffer
    - ...
2. Focus on readability over brevity. This means that the code must make the algorithm behind it easy to read, as opposed to reading out nicely in English. See [slide#7](https://talks.golang.org/2014/names.slide#7) vs [slide#8](https://talks.golang.org/2014/names.slide#8).
3. When declaring constants, try to group them logically based on their purpose. If they share the same use or are declarations of the same type, use a common prefix in the style of `(net/http).StatusCode` declarations where each constant is named using the `Status*` prefix.

## Imports


On top of the general gofmt rules on imports, they should be also grouped by:
1. Standard library import
1. Local imports
1. External imports

For example:
```golang
import (
	"context"
	"net/http"
	"net/http/httptest"

	"gopkg.in/DataDog/dd-trace-go.v1/contrib/net/http"
	"gopkg.in/DataDog/dd-trace-go.v1/ddtrace/mocktracer"

	"github.com/gorilla/websocket"
	"github.com/stretchr/testify/require"
)
```

## Tests

1. Test names must generally be one word. In Go, the test name is more of an identifier, as opposed to a description of the test like in other languages. If one word is not possible, it's fine to use two, but use a dash (`-`) to separate instead of space.
1. Use [sub-tests](https://blog.golang.org/subtests) instead of standalone tests, whenever grouping makes sense.
1. Factor out shared code to the top-level test and avoid repetition in multiple tests.

## Comments

1. Feel free to use inline comments wherever the code doesn't speak on its own. Use the `//` notation followed by a space.
1. Inline comments describing `if` statements should be placed inside the `if` statement on the first line.
1. Try to use correct grammar in the documentation and end sentences with a period.
1. Feel free to add URLs into comments, pointing to manuals, documentation, Github issues, PRs, or anything necessary to give the context.
1. Don't go overboard on wording, find the right balance between clarity and prose.