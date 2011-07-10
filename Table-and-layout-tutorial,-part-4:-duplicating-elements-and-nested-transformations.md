*Unfinished*

[[Part 1: The Goal|Table and Layout Tutorial, Part 1: The Goal]]  
[[Part 2: Resources and Selectors|Table and Layout Tutorial, Part 2: Resources and Selectors]]  
[[Part 3: Simple Transformations|Table and Layout Tutorial, Part 3: Simple Transformations]]  
Part 4: Duplicating Elements and Nested Transformations  
[[Part 5: Frozen Transformations, Including Snippets and Templates|Table and Layout Tutorial, Part 5: Frozen Transformations]]  

(Comments to [Brian Marick](https://github.com/marick), please.)

We'll now work on the [[tutorial herd HTML]]. Within it are `<tr>` elements like this:

```html
        <tr class="per_animal_row">
            <td>
                <input type="text" class="true-name" name="true-name"/>
            </td>
            <!--two more td elements-->
        </tr>
</form>
```

We want to replace that with N copies, with each copy transformed so that all the `<td>` element `name` attributes have been replaced with animal*N*[*original-value*]. (So the first `<td>` in the first `<tr>` would have `name=animal0["true-name"]`.

## Duplicating elements with clone-for
To duplicate elements, you use the `clone-for` transformation. It starts out looking like the ordinary `for` list comprehension:

```clojure
jcrit.server=> (transform herd [:tr.per_animal_row]  
                          (clone-for [i (range 4)] ...transformation...))
```

That implies iteration over `[0 1 2 3]`, making each value available to `...transformation...` via the symbol `i`, and collecting all the results together as a sequence. Each of those results must be a transformation---that is, a function that takes Enlive nodes and does something to them that produces Enlive nodes. In this particular case, there will be four transformations. 

We don't have to use "i", so let's begin by just using the identity transformation:

```clojure
jcrit.server=> (pprint 
                  (transform herd [:tr.per_animal_row]  
                             (clone-for [i (range 4)] identity)))
```

This works:
```clojure
({:tag :html,
 ...
     {:tag :tr,
          :attrs {:class "per_animal_row"}...}
     {:tag :tr,
          :attrs {:class "per_animal_row"}...}
     {:tag :tr,
          :attrs {:class "per_animal_row"}...}
     {:tag :tr,
          :attrs {:class "per_animal_row"}...}
  ...
```

Let's step through it to make sure it's clear *how* it works.

The `for` part of `clone-for` will produce this:
```clojure
[identity identity identity identity]
```

The `clone` part of `clone-for` will then apply each of these to the selection, something like this:
```clojure
jcrit.server=> (map (fn [transformation] (transformation ({:tag :tr...})))
                    [identity identity identity identity]
( ({:tag :tr...}) ({:tag :tr...}) ({:tag :tr...}) ({:tag :tr...}) )

`clone-for` also does the usual Enlive flattening of the result.

We could also choose to use the "loop index". For fun, let's make it the `content` of the `<tr>`:

```clojure
jcrit.server=> (pprint 
                  (transform herd [:tr.per_animal_row]  
                             (clone-for [i (range 4)] (content (str i)))))
({:tag :html,
 ...
         {:tag :tr, :attrs {:class "per_animal_row"}, :content ("0")}
         {:tag :tr, :attrs {:class "per_animal_row"}, :content ("1")}
         {:tag :tr, :attrs {:class "per_animal_row"}, :content ("2")}
         {:tag :tr, :attrs {:class "per_animal_row"}, :content ("3")}
```

It'd be easy to remove the `:class` attribute with `remove-class`. That raises an interesting question, though: how can we *both* remove the class and change the content? 

## Chaining transformations with do->

The `do->` macro is something like core Clojure's `->` macro: it threads a value through a succession of functions. The difference is that, like all other transformations, the value (the selected nodes) is implicit. (This is reminiscent of what's sometimes called [point-free style](http://www.haskell.org/haskellwiki/Pointfree).)

Here's our solution:

```clojure
jcrit.server=> (pprint 
                  (transform herd [:tr.per_animal_row]  
                             (clone-for [i (range 4)] 
                                        (do-> (content (str i))
                                              (remove-class "per_animal_row")))))
({:tag :html,
 ...
         {:tag :tr, :attrs {}, :content ("0")}
         {:tag :tr, :attrs {}, :content ("1")}
         {:tag :tr, :attrs {}, :content ("2")}
         {:tag :tr, :attrs {}, :content ("3")}
 ...
```

## Nested selections with group-for

## The generic transformation function

## Grabbing hold of the selected nodes