- Title: Unfolding definitions in Search

- Driver: Nathan van der Kamp

- Status: Draft

----

# Summary

In this RFC we propose the addition of an optional mode to the `Search` command which allows it to match definitions modulo delta-reduction, specifically unfolding of definitions in the types that are being matched against.

# Motivation

When searching for a pattern that matches an existing definition, objects that use that definition in their type are not found. This could be solved by unfolding definitions.

For example in the following snippet `negb_injective` will not be found, even though its type matches the search pattern when the definition of injective is unfolded.

```
Definition injective {A B : Type} (f : A -> B) := forall x y, f x = f y -> x = y.

Theorem negb_injective : injective negb.
Proof. ... Qed.

Search (?f ?x = ?f ?y -> ?x = ?y).  (* Doesn't find negb_injective *)
```

# Detailed design

WIP

# Drawbacks

As this proposal only adds optional functionality to `Search` it won't affect other components of Rocq.
Depending on the implementation it might become probibitively slow to use. Performance will need additional research once we have developed an initial prototype.

# Unresolved questions

- Will configuration to limit the maximum depth or search be required for performance?
- Should unfolding apply to definitions in the pattern (when possible)? This would allow `Search injective.` to find other 
- Should other reductions be used and should the user be able to choose which?