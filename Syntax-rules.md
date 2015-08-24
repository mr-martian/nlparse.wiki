```lisp
(make-instance 'ls-pat :optional t :next '() :name 'desc-prep
                       :nodes (list $:noun !:preposition ((:obj . :~)))
                       :fn (desc :<))
```

The parameters:
- optional
  - are there situations where this rule might not apply?
  - I'm not entirely sure whether this actually makes any difference, you should probably just set it to ```t```.
- next
  - a list of rules that might be applicable after this rule has been applied
  - e.g. "article noun" => "noun", next might be '(verb prep)
- name
  - the name of the rule
  - e.g. "article noun" => "noun" is called 'noun
- nodes
  - the pattern
- fn
  - what to do in case of a match
  - (desc :<) is make the right one (of 2) a description of the left one
  - (desc :>) is the same but in the other direction
  - (bind :< _key_) and (bind :> _key_) are as above but for keys other than ```:desc```