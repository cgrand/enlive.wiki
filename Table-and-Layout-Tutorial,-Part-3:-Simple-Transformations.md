*Unfinished*

[[Part 1: The Goal|Table and Layout Tutorial, Part 1: The Goal]]  
[[Part 2: Resources and Selectors|Table and Layout Tutorial, Part 2: Resources and Selectors]]  
Part 3: Simple Transformations  
[[Part 4: Duplicating Elements and Nested Transformations|Table and Layout Tutorial, Part 4: Duplicating Elements and Nested Transformations]]  
[[Part 5: Frozen Transformations, Including Snippets and Templates|Table and Layout Tutorial, Part 5: Frozen Transformations]]  

(Comments to [Brian Marick](https://github.com/marick), please.)

In this part, you'll learn how to **transform** one tree structure of Enlive nodes into another. We'll start with the nodes from the [[tutorial layout HTML]]. We'll start with this part of the tree:

```clojure
jcrit.server=> (pprint (select layout [:div#wrapper]))
({:tag :div,
  :attrs {:id "wrapper"},
  :content ("\n       " {:type :comment, :data "body"} "\n    ")})
```

Let's start with the identity transformation:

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

As a next step, let's assume some earlier use of `html-resource` gave us this list of nodes:

```clojure
(def page-content '({:tag :p, :content ("Hi, mom!")}))
```

Here's a `transform` that inserts that into the nodes derived from the [[tutorial layout HTML]], putting it inside the `<div id="wrapper">`:

```clojure
jcrit.server=> (pprint (transform layout
                                  [:div#wrapper]
                                  (fn [tag-node]
                                    (assoc tag-node :content page-content))))
({:tag :html,
 ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content ({:tag :p, :content ("Hi, mom!")})}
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
      :content ({:tag :p, :content ("Hi, mom!")})}
     "\n")}
   "\n\n")})
```

It's the same result.

You can give multiple arguments to `content`. Moreover, if any of the arguments has been wrapped up in a sequential, you needn't bother unwrapping them: 

```clojure
jcrit.server=> (pprint (transform layout 
                                  [:#wrapper] 
                                  (content "\n" 
                                           [[[page-content]]]  ; <== wrapped
                                           "\n"
                                           page-content)))
     ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content
      ("\n"
       {:tag :p, :content ("Hi, mom!")}  ; <== unwrapped
       "\n"
       {:tag :p, :content ("Hi, mom!")})}
     ...
```

The [[tutorial layout HTML]] has a `<script id="jquery-code">` tag that should be transformed to contain a particular page's jQuery code. That code's provided as a vector of strings:

```clojure
(def jquery-content ["$('input.true-name').first().focus();"
                     "if (a < b) foo();"])
```                      

To insert it into the right place, this suffices:
```clojure
jcrit.server=> (pprint (transform layout [:script#jquery-code]
                                  (content "\njQuery(function() { \n"
                                           jquery-content
                                           "\n});\n")))
   ...
     {:tag :script,
      :attrs {:type "text/javascript", :id "jquery-code"},
      :content
      ("\njQuery(function() { \n"
       "$('input.true-name').first().focus();"
       "if (a < b) foo();"
       "\n});\n")}
     "\n")}
   ...
```

Notice that the string input is not subject to HTML escapes. (The `<` stays an `<`; it doesn't become an `&lt`.)

## emit*

The previous sentence doesn't really provide the right assurance about HTML escapes. `transform` produces a huge pile of nodes---how do we know escaping doesn't happen after those nodes are converted into the string that'll be sent to the browser in an HTML Response? 

Nodes are converted to strings with `emit*`. Note: *strings*; the output is a sequence of strings, not a single joined string. So here's the way to see the final result:

```clojure
jcrit.server=> (def transformed (transform layout 
                                           [:script#jquery-code]
                                           (content "\njQuery(function() { \n"
                                                    jquery-content
                                                    "\n});\n")))
#'jcrit.server/transformed
jcrit.server=> (print (apply str (emit* transformed)))
<!DOCTYPE html>
<html>
<head>
    <title>Critter4Us</title>
    <link type="text/css" rel="stylesheet" href="/css/reset.css" />
    <script type="text/javascript" src="/js/jquery.js"></script>
    <script type="text/javascript" src="/js/c4.js"></script>
    <script type="text/javascript" id="jquery-code">
jQuery(function() { 
$('input.true-name').first().focus();if (a < b) foo();
});
</script>
...
```

## at

We now have the tools to transform the [[tutorial layout HTML]] nodes into their final form: first, substitute the page contents, then add the jQuery code:

```clojure
jcrit.server=> (pprint (-> layout
                           (transform [:#wrapper] (content page-content))
                           (transform [:#jquery-code] 
                                      (content "\njQuery(function() { \n"
                                               jquery-content
                                               "\n});\n"))))
({:tag :html,
 ...
     {:tag :script,
      :attrs {:type "text/javascript", :id "jquery-code"},
      :content
      ("\njQuery(function() { \n"
       "$('input.true-name').first().focus();"
       "if (a < b) foo();"
       "\n});\n")}
  ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content ({:tag :p, :content ("Hi, mom!")})}
     "\n")}
   "\n\n")})
```

That works, but it's not wildly appealing. This looks better:

```clojure
jcrit.server=> (pprint
                 (at layout 
                     [:#wrapper] 
                     (content page-content)

                     [:#jquery-code]
                     (content "\njQuery(function() { \n"
                              jquery-content
                              "\n});")))
({:tag :html,
  ...
     {:tag :script,
      :attrs {:type "text/javascript", :id "jquery-code"},
      :content
      ("\njQuery(function() { \n"
       "$('input.true-name').first().focus();"
       "if (a < b) foo();"
       "\n});")}
  ...
     {:tag :div,
      :attrs {:id "wrapper"},
      :content ({:tag :p, :content ("Hi, mom!")})}
     "\n")}
   "\n\n")})
```

Note: you're probably not supposed to assume that the transformations will be made in a particular order.

# Other transformations 

The original [[tutorial layout HTML]] had an important comment inside the wrapper `<div>`:

```html
    <div id="wrapper">
       <!--body-->
    </div>
```

We replaced it, doubtless leaving anyone viewing the final page's source completely bewildered. How could we retain it? With **append**:

jcrit.server=> (pprint 
                 (transform layout [:#wrapper] 
                            (append page-content)))
({:tag :html,
     {:tag :div,
      :attrs {:id "wrapper"},
      :content
      ("\n       "
       {:type :comment, :data "body"}   ; <<== Still there.
       "\n    "
       {:tag :p, :content ("Hi, mom!")})}
     "\n")}
   "\n\n")})
```



We can now write a function that does all the work of transforming the [[tutorial layout HTML]] into a useful string. It would look like this:

[[Part 4: Duplicating Elements and Nested Transformations|Table and Layout Tutorial, Part 4: Duplicating Elements and Nested Transformations]]  
