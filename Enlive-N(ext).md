# Enlive N(ext)

Notes on the direction of Enlive. This is not a road map.

* Removes distinction between templates and snippets
  * Need to define a new seq type and a `as-nodes` function
  * Seq support is nearly mandatory for Ring
    * Or explicit call to a serialization fn?
  * snippets sub selection through `:only` option
* More options
  * parser, encoding, http client, serializer...
  * standard way to specify them
* move away from TagSoup (better html 5 support)
* new state machine (shared with regex)
* static CSS-in-string selectors
  * no dynamic support
    * dynamic only through [:traditional :selectors]
* hiccup-like helper
* parallel execution of selectors by default
* new macro to replace template/snippet
  * ternary rhythm (selector op data)
  * extensible (net.cgrand.xmacros)
  * paves the way for Clojurescript

Sample

    (deftemplate name resource 
      docstring? 
      :opt1 XXX :opt2 YYY
      ([args]
        sel1 op1 data1
        sel2 op2 data2)
      other arities)

