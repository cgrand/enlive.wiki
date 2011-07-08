[[Table and Layout Tutorial, Part 1: The Goal]]

(Comments to [Brian Marick](https://github.com/marick), please.)

At this point, I recommend you [download a version of the Critter4Us app](https://github.com/marick/jcrit/tree/enlive-tutorial) as an easy way to get HTML files.  Alternately, you can look at [[tutorial layout html]] and [[tutorial herd html]]

Enlive obeys the classpath when looking for what it calls **resources**. In our case, resources are sources of HTML text. That encourages me to put HTML files right next to the code that processes them:

![A directory hierarchy](http://exampler.com/images/table-tut-2-1.png)

In order learn about loading up a resource, do this:

```clojure

1429 $ lein repl
REPL started; server listening on localhost port 53116
jcrit.server=> (use 'clojure.pprint)
nil
jcrit.server=> (use 'net.cgrand.enlive-html)
nil
jcrit.server=> (def herd (html-resource "jcrit/views/herd_changes.html"))
#'jcrit.server/herd
jcrit.server=> (def layout (html-resource "jcrit/views/layout.html"))
#'jcrit.server/layout
```

Once a resource has been loaded, what does it look like?

```clojure
jcrit.server=> (pprint herd)
({:tag :html,
  :attrs nil,
  :content
  ({:tag :body,
    :attrs nil,
    :content
    ({:tag :form,
     ...
```

Enlive **nodes** are maps with keys `:tag`, `:attrs`, and `:content`. Content values are lists with a combination of strings and nodes:

```clojure
    ({:tag :form,
      :attrs {:method "post", :action "/herd-changes"},
      :content
      ("\n    "         ;; A string
       {:tag :table,
        :attrs nil,
        ...
```

Enlive functions that work on nodes can take either a single node or a sequence of nodes.

## Selectors



We can use **selectors** to grab pieces of node trees. A selector is enclosed in square brackets. If you want to look at all trees rooted at a particular tag, you'd type something like this:

```clojure
jcrit.server=> (pprint (select layout [:div]))
({:tag :div,
  :attrs {:id "wrapper"},
  :content ("\n       " {:type :comment, :data "body"} "\n    ")})
```

