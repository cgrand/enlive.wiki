[[Table and Layout Tutorial, Part 1: The Goal]]

[[Table and Layout Tutorial, Part 2: Resources and Selectors]]

(Comments to [Brian Marick](https://github.com/marick), please.)

In this part, you'll learn how to **transform** one tree structure of Enlive nodes into another. We'll start with the nodes from the [[tutorial layout HTML]]. We'll concentrate on this part of the tree:

```clojure
jcrit.server=> (pprint (select layout [:div#wrapper]))
({:tag :div,
  :attrs {:id "wrapper"},
  :content ("\n       " {:type :comment, :data "body"} "\n    ")})
```

To start with, let's do the identity transformation:

```clojure
jcrit.server=> (pprint (transform layout [:div#wrapper] identity))
({:tag :html,
  :attrs nil,
  :content
  ("\n"
   {:tag :head,
    :attrs nil,
    :content
   ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content ("\n       " {:type :comment, :data "body"} "\n    ")}
     "\n")}
   "\n\n")})
```

`transform` takes three arguments. The first is an entire tree or sequence of trees. The second is a selector that picks some subtrees to transform. The final is a function that takes a subtree and returns a new one. Notice that the return value is the entire transformed input, not merely the transformed subtrees.

To start, let's assume the content we want to insert is this set of nodes:

```clojure
jcrit.server=>  (def page-content {:tag :p, :content "Hi, mom!"})
```

Here's a `transform` that does the job:

```clojure

jcrit.server=> (pprint (transform layout
                                  [:#wrapper]
                                  (fn [tag-node]
                                    (assoc tag-node :content page-content))))
({:tag :html,
 ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content {:tag :p, :content "Hi, mom!"}}
     "\n")}
   "\n\n")})
```

That third argument is a lot of characters to type to mean "replace the content", so Enlive provides an abbreviation:

```clojure
jcrit.server=> (pprint (transform layout
                                  [:#wrapper]
                                  (content page-content)))
({:tag :html,
 ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content ({:tag :p, :content "Hi, mom!"})}
     "\n")}
   "\n\n")})
```

Notice a slight difference: our new `page-content` is wrapped in a sequential. For your convenience, Enlive treats singletons and sequentials the same way, which (internally) means converting singletons to sequentials. It also flattens trees for you. Consider this alternate use of `content`:

```clojure
jcrit.server=> (pprint (transform layout 
                                  [:#wrapper] 
                                  (content page-content 
                                           page-content
                                           (list page-content))))
     ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content
      ({:tag :p, :content "Hi, mom!"}
       {:tag :p, :content "Hi, mom!"}
       {:tag :p, :content "Hi, mom!"})} ; Look, ma, no nesting!
     "\n")}
   "\n\n")})
```

We also need to accept some Javascript code (expressed as strings) and insert it in the appropriate `<script>` tag, wrapped inside the jQuery wrapper that runs that code after the DOM is loaded. I'll indulge in my pickiness about formatting and use this function to create a nice string:

```clojure
jcrit.server=> (defn jquery-wrap [& lines]
                  (cl-format nil "~%jQuery(function() {~%~{  ~A~%~}});~%" lines))
#'jcrit.server/jquery-wrap
jcrit.server=> (println (jquery-wrap "foo();" "bar();"))

jQuery(function() {
  foo();
  bar();
});
```

To insert it into the right place, this suffices:
```clojure
(pprint (transform layout [:script#jquery-code]
                                  (content (jquery-wrap "if (a < b) foo();"))))
   ...
     {:tag :script,
      :attrs {:type "text/javascript", :id "jquery-code"},
      :content ("\njQuery(function() {\n  if (a < b) foo();\n});\n")}
     "\n")}
```

Notice that the string input is not subject to HTML escapes. (The `<` stays an `<`; it doesn't become an `&lt`.)