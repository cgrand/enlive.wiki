[[Part 1: The Goal|Table and Layout Tutorial, Part 1: The Goal]]  
[[Part 2: Resources and Selectors|Table and Layout Tutorial, Part 2: Resources and Selectors]]  
[[Part 3: Simple Transformations|Table and Layout Tutorial, Part 3: Simple Transformations]]  
[[Part 4: Duplicating Elements and Nested Transformations|Table and Layout Tutorial, Part 4: Duplicating Elements and Nested Transformations]]  
Part 5: Frozen Transformations, Including Snippets and Templates

(Comments to [Brian Marick](https://github.com/marick), please.)

Up to now, we've been computing transformations immediately. In a web server, though, the transformations have to be stored and run on demand. There are three common scenarios:

* The transformation is to take a list of nodes as input and produces another list as output.
* It takes an HTML resource as input and produces a list of nodes as output.
* It takes an HTML resource as input and produces strings as output.

## transformation: varying nodes and fixed arguments &rArr; nodes

Suppose that you often want to wrap the `<div>` with id `wrapper` in another div that sets the `text-align` to `center`. It's easy to make a function to do that:

```clojure
(defn center [nodes] 
  (transform nodes [:#wrapper] 
             (wrap :div {:style "text-align: center;"})))
```

That would be called like this:

```clojure
jcrit.server=> (pprint (center layout))
({:tag :html,
 ...
     {:tag :div,
      :attrs {:style "text-align: center;"},
      :content
      [{:tag :div,
        :attrs {:id "wrapper"},
        :content
  ...
```

Now suppose you want two functions, `ltr` and `rtl`, to set the `dir` (text direction) attribute on a `<title>`. That's also fairly easy:

```clojure
(defn direction [dir]
                  (fn [nodes] (transform nodes [:title] (set-attr :dir dir))))
 (def ltr (direction "ltr"))
 (def rtl (direction "rtl"))
```

And a call:

```clojure
jcrit.server=> (pprint (ltr layout))
({:tag :html,
 ...
     {:tag :title, :attrs {:dir "ltr"}, :content ("Critter4Us")}
 ...
```

```clojure
You could even combine the two:
(defn direction [dir]
   (fn [nodes] (at nodes
                   [:#wrapper] 
                   (wrap :div {:style "text-align: center;"})

                   [:title]
                   (set-attr :dir dir))))

jcrit.server=> (def ltr (direction "ltr"))
#'jcrit.server/ltr
jcrit.server=> (pprint (ltr layout))
({:tag :html,
 ...
     {:tag :title, :attrs {:dir "ltr"}, :content ("Critter4Us")}
 ...
     {:tag :div,
      :attrs {:style "text-align: center;"},
      :content
 ...
```

That's all well and good, but the use of `nodes` is completely stylized. It adds clutter to no good end. The `transformation` macro eliminates it:

```clojure
(def center (transformation [:#wrapper] 
              (wrap :div {:style "text-align: center;"})))


(defn direction [dir]
   (transformation
     [:#wrapper] 
     (wrap :div {:style "text-align: center;"})

     [:title]
     (set-attr :dir dir)))
(def ltr (direction "ltr"))
```

Notice that `transformation` allows the full `at` syntax.

## snippet*: fixed nodes and varying arguments to nodes

The functions we created above contained transformations whose parameters (like the direction) were fixed at creation time, said functions then being applicable to a variety of nodes. In a web application, you more typically have a fixed set of nodes and vary the parameters (what you plug into the nodes). `snippet*` can be used for that.

```clojure
jcrit.server=> (def directional-layout
                    (snippet* layout [direction]
                             [:title]
                             (set-attr :dir direction)

                             [:#wrapper] ; also center - just to illustrate at-syntax
                             (wrap :div {:style "text-align: center;"})))
jcrit.server=> (pprint (directional-layout "ltr"))
({:tag :html,
 ...
     {:tag :title, :attrs {:dir "ltr"}, :content ("Critter4Us")}
 ...
     {:tag :div,
      :attrs {:style "text-align: center;"},
      :content
      [{:tag :div,
        :attrs {:id "wrapper"},
 ...
```
jcrit.server=> 

## snippet: fixed resource to nodes
## template: fixed resource to strings
## Plugging into Noir
