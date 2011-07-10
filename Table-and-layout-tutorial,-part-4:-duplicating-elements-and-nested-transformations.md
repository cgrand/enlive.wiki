*Unfinished*

[[Part 1: The Goal|Table and Layout Tutorial, Part 1: The Goal]]  
[[Part 2: Resources and Selectors|Table and Layout Tutorial, Part 2: Resources and Selectors]]  
[[Part 3: Simple Transformations|Table and Layout Tutorial, Part 3: Simple Transformations]]  
[[Part 4: Duplicating Elements and Nested Transformations|Table and Layout Tutorial, Part 4: Duplicating Elements and Nested Transformations]]  
[[Part 5: Frozen Transformations, Including Snippets and Templates|Table and Layout Tutorial, Part 5: Frozen Transformations]]  

(Comments to [Brian Marick](https://github.com/marick), please.)


Something like:

```clojure
(pprint (transform herd [[:input (attr= :type "submit")]] (clone-for [x (range 3)])))

(pprint (transform herd [[:input (attr= :type "submit")]] (clone-for [x (range 3)] (substitute page-content))))

(pprint (transform herd [:tr.per_animal_row] (clone-for [x (range 3)] [(attr= :name "true-name")] (set-attr :name (str x x x x x x x x x x "TRUETRUETRUETRUETRUE")))))
```