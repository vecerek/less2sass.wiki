This document contains ideas, problems and possible solutions I have come across during my studies of main differences between languages Less and Sass in a categorized manner. Its purpose is to make the differences clear, thus enabling the start of the implementation of the converter. Let’s begin.

## 1 Variables
### Variable scopes
There is a slight difference in the variable scopes of Less and Sass. Before Sass v3.4.12, there was no local variable scope. If you changed the variable's value e.g. in a ruleset, the change had been propagated right to the global scope. Local changes were global, indeed. After the mentioned release of Sass, it started to handle the variables much like Less. However, there is still a huge difference in handling the variable scopes.
#### Less' variable scope
Less uses execution stack, so the interpreter knows exactly, what is a variable's value in a given context. In the beginning of the interpretation, a global execution context is created. Each call of a ruleset, or a mixin creates a new execution context, that is put on the top of the execution stack. If a variable doesn't have a value in the given context, it moves to the outer context - meaning the context one below the current in the execution stack - and look for its value there, repeating this process until it gets to the global execution context. Let's have a look at an example:
```
.lazy-eval-scope {
  width: @var;
  @a: 9%;
}

@var: @a;
@a: 100%;

.scope {
  width: @var;
}
```
Other thing is, that the variables are passed by reference. It means, that assigning `@a` to `@var` will assign the memory address of the variable `@a` to the variable `@var` instead of its value. In this example, the global execution context(GEC) will keep records of two variables and their values - `@a` will have a value of 100% and `@var` has the value of `@a`'s address in memory. Both selectors create another execution contexts. The first keeps record of `@a` - its value is 9% - and `@var` is not defined here. Having said that, the interpreter will have a look at the next execution context in the execution stack - the GEC. There, it finds out, that the `@var` is linked to `@a`'s memory address and it remembers its current value - 100%. Then it returns to the local execution context and searches for another possible declaration of `@a` and rewrites its value, thus resulting with the value 9%.
### Variable interpolation:
- selectors: OK
- urls: OK
- import statements: PROBLEM
    + Less uses lazy evaluation, that makes the dynamic import possible. This feature is missing out of Sass.
    + Possible solution: replace the variable interpolation with its value in the process of code generation.
- properties: OK
- variable variables: PROBLEM
    + same problem and same possible solution as with the import statements.

### Lazy loading
- _PROBLEM:_ Less and Sass differ here in their principles, so the same variable declaration order can mess up the things resulting with different values of variables.
- _SOLUTION:_ Change the variable declarations’ order in the process of AST transformation.
See examples: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/01_variables/06_lazy_loading.less)-[Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/01_variables/06_lazy_loading.scss) and [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/01_variables/07_lazy_loading.less)-[Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/01_variables/07_lazy_loading.scss)

### Default variables
In both languages the new value rewrites the old one,so here’s nothing to do about it, except the variables’ declaration order due to the lazy loading of Less.

## 2 Extend
The extend in Sass, after reading tons of articles, is still quite mystical to me. There are minor syntactical differences compared to Less, e.g. you can’t extend with multiple selectors in one single line, you have to write each extend on a separate one.
The Sass’s extend is mystical to me from the perspective of a stylesheet author. Its behaviour is similar to the Less’ extend with the parameter ‘all’. The difference is, that it creates the combinations of non-declared selectors, as well. Sometimes it could save a lot of work for the author but it could also make the stylesheet much more unreadable and also, in a few cases, it could lead to some unexpected behavior of the stylesheet, in my opinion.

It’s quite an interesting food for thought when considering the conversion between these two stylesheet generators because it can’t be equivalent due to the different meaning of the extend statements. It’s questionable, whether this difference would be acceptable. A very nice example can be found here: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/02_extend/02_extend_attached_to_selector.css) lines 17-20, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/02_extend/02_extend_attached_to_selector.css) lines 19-21. As we can see, the CSS generated out of the Sass script contains one extra selector for the given property(ies).

### Syntax
Covered in one of the paragraphs above.  
_PROBLEM:_ No multiple extensions on one line.  
_SOLUTION:_ Put those extends on separate lines.

### Extend attached to selector
_PROBLEM:_ the difference in syntax, Sass does not support this kind of syntax.  
_SOLUTION:_ use nested extend instead.

- Extend with nested selector 
    + _PROBLEM:_ ‘@extend div pre;’ is not supported in Sass
    + _SOLUTION:_ 
        1 create a placeholder e.g. ‘%div_pre’ associated with the properties of the nested class
        2 extend the nested class instead of declaring the properties in its scope
        3 extend the intended selector with the placeholder
    + EXAMPLE: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/02_extend/04_extending_nested_selectors.less), [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/02_extend/04_extending_nested_selectors.scss)

### Extend inside ruleset
OK. It’s the default Sass syntax.

### Exact matching with extend
Less uses strict matching of selectors only, whereas Sass is more lenient and flexible about it.

_PROBLEM:_ Less would omit these extends and Sass would find the selector’s occurrence in in more complex selectors, if such exists and to the extension.  
_SOLUTION:_ Ignore these extends during the code generation or AST transformation process.

### nth Expression
Less treats the unquoted, single and double quoted identifiers (like type=text, ‘text’ or “text”) the same way, but leading to some redundancy of selectors opposed to Sass. This feature causes no problem in conversion.

### Extend “all”
Sass treats its @extend like this by default. During the code generating process the “all” parameter should be omitted.

### Selector interpolation with extend
Less doesn’t recognize interpolated selectors with extend. Usually it throws an exception, that says “extend ‘interpolated_selector’ has no matches”.

_PROBLEM:_ Sass is able to cope with these kind of selectors, thus it would create extra stylesheet rules, which would break the equivalence of the conversion.  
_SOLUTION:_ In the AST transformation process, the extends using interpolated selectors should be omitted.

- Selector interpolation:
    + _PROBLEM:_ In Sass, this process works a bit different, than in Less. Sass can’t interpolate selectors starting with (#) ids and (.) classes.
    + _SOLUTION:_ save the selector without the leading character (# or .) and put it in front of the interpolation itself.

### Scoping / Extend inside @media
_PROBLEMS:_  

1. In Less, the extend written inside a media declaration does not match selectors inside nested declaration. Example: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/02_extend/09_extend_inside_media.less), lines 16-23
2. Sass can’t extend a selector inside the @media with a selector, that is found outside the @media directive, as well. Example: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/02_extend/09_extend_inside_media.less), lines 1-9

_SOLUTIONS:_  

1. Omit those extensions.
2. Use the “ordinary” placeholder replacement method, see [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/02_extend/09_extend_inside_media.scss) script, lines 1-14

## 3 Mixins
One of the most important syntactic and semantic difference in the use of mixins is its flexibility, hence Less handles mixin definitions and calls much more lenient opposed to Sass. Since Less supports selectors as mixin declarations, its name can start off with a ‘.’ or ‘#’. To solve the naming problem, there should be a replacement in the generated Sass file e.g.: ‘class_’ for ‘.’ and ‘id_’ for ‘#’.

### Selectors as mixins
_PROBLEM:_ In Less, a mixin’s definition is syntactically indistinguishable from a selector’s one. Whereas, in Sass the mixin directives are properly declared. In Less, the use of a mixin can be done in a bit flexible way - the use of parenthesis is optional.  
_SOLUTION:_ Beside the selector, an equivalent mixin has to be declared, as well. In case of multiple mixins as selectors ([Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/03_mixins/01_selectors_as_mixins.less), lines 1-3), the mixins in Sass have to be generated for each of the selectors, distinctly. However, the distinct mixin declarations can inherit the properties from each other ([Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/03_mixins/01_selectors_as_mixins.scss), lines 1-6).  

### Not outputting the mixin
Since Sass does not output any style through the mixins’ declarations, there is no problem to solve.

### Selectors in mixins
Sass supports that, as well.

### Namespaces
_PROBLEM:_ Sass does not support any kind of namespacing, although [the project might evolve in this kind of direction](https://groups.google.com/forum/#!topic/sass-lang/9RSxJrtvMIo). However, the namespacing will be solved in other means opposed to the Less’ way - most probably it will look like the Python’s module/import system.  
_SOLUTION:_ Until the module/import system arrives to Sass, the only solution that comes to my mind is extracting the mixin declaration out of the namespace, change its name according to some fixed conventions and use it like that. The generated mixin definition should be placed at the root - it’s a pity, that the @at-root directive can’t help us accomplishing this one more easily.  
_EXAMPLE:_ [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/03_mixins/04_namespaces.less) file, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/03_mixins/04_namespaces.scss) file

### Guarded namespaces
_PROBLEM:_ There is no real support for namespaces in Sass.  
_SOLUTION:_ The guard shall be nested inside the mixin as conditional.  
_EXAMPLE:_ [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/03_mixins/05_guarded_namespaces.less) file, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/03_mixins/05_guarded_namespaces.scss) file

### Important keyword
_PROBLEM:_ Sass’ mixins don’t support turning all the defined properties !important. It has to be kinda “hacked”.  
_SOLUTION:_ Generate additional code to the affected mixins, thus making them support the the important keyword ‘ala’ Less.  
_EXAMPLE:_ [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/03_mixins/06_important_keyword.less) file, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/03_mixins/06_important_keyword.scss) file

## 4 Parametric mixins

### Mixins with multiple parameters
_PROBLEM:_ Less does not override its mixin declarations, opposed to Sass. The behavior of Less is as follows.  
> It is legal to define multiple mixins with the same name and number of parameters. Less will use properties of all that can apply. If you used the mixin with one parameter e.g. .mixin(green);, then properties of all mixins with exactly one mandatory parameter will be used.  
([Less language features](http://lesscss.org/features/#mixins-parametric-feature-mixins-with-multiple-parameters))

_SOLUTION:_ Merging the mixins with the same name, put all the parameters with their default values together, where the latest defined default value will be applied, hence Less during the code generation would overwrite the properties accordingly to the order of mixins’ declaration. However, there could appear some problematic cases. In these cases, the AST should be analysed furthermore and, most probably, one of the conflicting parameters should be renamed, thus resolving the conflict.  
If no default values are declared, the same named mixins should be merged, just like before but instead of putting the mixin’s content together, each content should be declared according to the number of passed parameters (if-elseif-else branching).

### Named parameters
No difference here.

### The @arguments variable
_PROBLEM:_ Sass has no special variable returning the value of the mixin’s arguments, at least not a one known to me.  
_SOLUTION:_ Create a list out of all the parameters and use it instead of @arguments.  
_EXAMPLE:_ [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/04_parametric_mixins/03_%40arguments_variable.less) file, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/04_parametric_mixins/03_%40arguments_variable.scss) file

### Advanced arguments and @rest variable
No significant difference here.

### Pattern matching
_PROBLEM:_ Less’ mixins have a very particular behaviour. They can work like a switch directive. Sass does not register multiple functions of the same name. The last defined is the only one being registered.  
_SOLUTION:_ Proper AST analysis is needed to recognize these situations and merge those mixins’ declaration into one single mixin in the conversion process. Inside of this merged mixin an if-elseif-else construction is needed to decide which content shall be output.  
_EXAMPLE:_ [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/04_parametric_mixins/05_pattern_matching.less) file, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/04_parametric_mixins/05_pattern_matching.scss) file

_*Note: if more mixins with identical names and different number of arguments shall appear in the source less file, a more complex merge in combination with the one described in the section [Mixins with multiple parameters] (https://github.com/vecerek/less2sass/wiki/Language-Differences#mixins-with-multiple-parameters) should be applied._

## 5 Mixins as functions
_PROBLEM:_ Mixins in Less also copy the variables and nested mixins defined inside them to the caller’s scope. On the other hand, in Sass, there is nothing of this kind.  
_SOLUTION:_ During the process of generating code, the called mixin has to be analyzed for variable existence and copy the found variables into the caller’s scope, if they meet the requirements set by Less.

> Variables and mixins defined in a mixin are visible and can be used in caller's scope. There is only one exception, variable is not copied if the caller contains a variable with the same name (that includes variables defined by another mixin call). Only variables present in callers local scope are protected. Variables inherited from parent scopes are overridden.  
([Less Language Features](http://lesscss.org/features/#mixins-as-functions-feature))

_OPTIMIZATIONS:_  
- The defined mixin should be analyzed, whether the variable is used inside the mixin itself. The variables, that play no role in the given mixin, should be omitted, since their local existence does not make sense.  
See examples: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/05_mixins_as_functions/01_variable_import_from_mixin.less) lines 1-11, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/05_mixins_as_functions/01_variable_import_from_mixin.scss) lines 1-12  
In some cases the whole mixin call should be omitted, [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/05_mixins_as_functions/01_variable_import_from_mixin.less) lines 26-34, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/05_mixins_as_functions/01_variable_import_from_mixin.scss) 27-33  
- One line mixins, that have function-like behavior, could be turned into functions indeed.  
See example: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/05_mixins_as_functions/01_variable_import_from_mixin.less) lines 15-22, [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/05_mixins_as_functions/01_variable_import_from_mixin.scss) lines 18-25


## 6 Passing Rulesets to Mixins
> A detached ruleset is a group of css properties, nested rulesets, media declarations or anything else stored in a variable. You can include it into a ruleset or another structure and all its properties are going to be copied there. You can also use it as a mixin argument and pass it around as any other variable.  
([Less features documentation](http://lesscss.org/features/#detached-rulesets-feature))

_PROBLEMS:_  
- In Sass, you can’t pass rulesets into variables. Even though, you can pass rulesets to mixins but the ruleset is considered as 1 special variable, the @content. Whereas, in Less, you are able to pass multiple rulesets as distinct arguments to a mixin.  
- A detached ruleset call unlocks (returns) all its mixins into caller the same way as mixin calls do. However, it does NOT return variables.

_SOLUTION:_  
- No solution, yet. It is difficult to come up with something, that would keep the dynamics of this Less feature.  
- If there would be an option to call mixins dynamically, in Sass, it would make the job easier. Then, we could simply replace the variables with mixin calls and pass their names as variables instead of the rulesets.  
- The mixin definitions inside of a ruleset should be copied either into each of the mixin caller’s blocks or at the script’s root to make it accessible in every scope. However, I would tend to the former solution, as it does not result in naming conflicts, even though it breaks the DRY convention.

### Scoping

_PROBLEM:_  
> A detached ruleset can use all variables and mixins accessible where it is defined and where it is called. Otherwise said, both definition and caller scopes are available to it. If both scopes contains the same variable or mixin, declaration scope value takes precedence.  
([Less features documentation](http://lesscss.org/features/#detached-rulesets-feature-scoping))

_SOLUTION:_ Variables should be copied from the caller scope to the definition scope, thus breaking the DRY convention, again.  
[Less examples](https://github.com/vecerek/less2sass/tree/master/doc/examples/less/06_passing_rulesets_to_mixins)

## 7 Import Directives  
No differences.  

### File extensions  
_PROBLEM:_ If Sass tries to read a file with incompatible extension, it evaluates it as unreadable, even though the code inside is actually a syntactically valid sass or scss file.  
_SOLUTION:_ Create also a copy of the imported file and add a valid extension at its end and use the copy in the import statement. See example: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/07_import_directives/02_file_extensions.less), [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/07_import_directives/02_file_extensions.scss)

Also the converter should keep looking at the import’s filenames, since filenames starting with an underscore would be treated as reference imports in Less.

### Nested imports  
No differences.

## 8 Import Options  
> Less offers several extensions to the CSS @import CSS at-rule to provide more flexibility over what you can do with external files.  
([Less features documentation](http://lesscss.org/features/#import-options))

The following import directives have been implemented in Less:  
- _reference:_ use a Less file but do not output it
- _inline:_ include the source file in the output but do not process it
- _less:_ treat the file as a Less file, no matter what the file extension
- _css:_ treat the file as a CSS file, no matter what the file extension
- _once:_ only include the file once (this is default behaviour)
- _multiple:_ include the file multiple times
- _optional:_ continue compiling when file is not found

Sass natively supports only the options _once_ and _reference_, where the former is the default behaviour and the latter can be achieved by putting an underscore at the beginning of the file to be imported.

SOLUTION: No clue.

## 9 Mixin guards
> In trying to stay as close as possible to the declarative nature of CSS, Less has opted to implement conditional execution via **guarded mixins** instead of _if/else_ statements, in the vein of _@media_ query feature specifications.  
([Less feature documentation](http://lesscss.org/features/#mixin-guards-feature))

Our approach in [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/09_mixin_guards/01_mixin_guards.scss) will be the inverse of the one used by [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/09_mixin_guards/01_mixin_guards.less) - nesting the guards inside the mixin definition as if/else statements. As described in former sections, all mixins with the same name and compatible argumentlist are applied in Less, if the the condition of the guards are evaluated as true.

### Guard Comparison Operators
There is a tiny difference in handling and evaluating the true value. In Less, the variable must have the true value assigned in order to be evaluated true. Whereas in Sass, all values except null, false, 0, and empty string are evaluated as true.  
_SOLUTION:_ In Sass, a complete check should be done. Example: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/09_mixin_guards/02_guard_comparison_operators.less) lines 1-3, [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/09_mixin_guards/02_guard_comparison_operators.scss) lines 2-4

### Guard Logical Operators
In Less, you use a ‘,’ (comma) as the logical OR operator, whereas in Sass you use ‘or’.  
Example: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/09_mixin_guards/03_guard_logical_operators.less) lines 7-9, [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/09_mixin_guards/03_guard_logical_operators.scss) lines 5-7

### Type Checking Functions  
Basic type checking functions in Less:  
- _`iscolor`:_ Returns true if a value is a color, false otherwise.
- _`isnumber`:_ Returns true if a value is a number, false otherwise.
- _`isstring`:_ Returns true if a value is a string, false otherwise.
- _`iskeyword`:_ In reality, it does not check, whether the parameter equals to any Less or CSS keywords. Instead, it checks, whether the string literal contains quotes, or not. Returns true, if no quotes are present in the literal.
- _`isurl`:_ Returns true, if the parameter has the format url\([url-format]\), false otherwise.
- _`isruleset`:_ Returns true if a value is a ruleset, false otherwise.

In Sass, there exists only one built-in function, that checks for the data type. It is the function `type-of(parameter)` and returns the parameter’s data type (number, string, boolean, color).

_PROBLEMS:_

1. In Sass, the function `type-of()` returns string for Less-like strings and keywords, as well.  
2. A built-in function for keyword checking does not exist.  
3. A built-in function for url checking does not exist.  
4. A built-in function for ruleset checking does not exist, as you can’t assign such a value to variables.  

_SOLUTIONS:_

1. No solution possible, since in Sass you can’t check, whether the string literal contains apostrophes or not. Still, there would be a possibility to check it, if the `==` (equals) operator would be able to differentiate between the quoted and unquoted string literals. Or, the function ‘quote()’ would encase the quoted string literal in additional quotes and escape those inside the original literal itself. Example: [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/09_mixin_guards/04_type_checking_functions.scss), lines 12-13  
2. The `iskeyword()` function could be replaced by an if statement - example: Sass file, lines 19-20 - if the above requirements would have been met.  
3. The `isurl()` function can be implemented with internal string-functions. Example: Sass file, lines 26-30.  
4. No solution, yet. The whole `isruleset()` case is more complicated, whereas - in Sass - there is no possibility to assign rulesets to variables. It could be easily solved, if the variable interpolation would work in mixin inclusions. In this situation, we could just create a mixin instead of passing the ruleset to a variable and check for the mixin’s existence.

Example:  

    @mixin a_ruleset() {
      border: none;
    }
    @mixin tmp_ruleset() {
      color: black;
    }
    @mixin ruleset($a) {
      @if mixin-exists($a) {
        @include #{$a};
      }
    }

    .class-ruleset {
      $a: a_ruleset;
      @include ruleset(tmp_ruleset);
      @include ruleset($a);
    }

### Specific unit checking functions:
- _`ispixel`_
- _`ispercentage`_
- _`isem`_
- _`isunit`_

In Sass, there are no specific unit checking functions. There is only one function implemented for the purpose of retrieving the type of the unit. It is the ‘unit()’ function and takes 2 parameters. Exactly like the Less’ `isunit()` function.   
All examples here: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/09_mixin_guards/04_type_checking_functions.less), [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/09_mixin_guards/04_type_checking_functions.scss).

### Conditional mixins  
The `default()` guard in Less works exactly like an else statement. That’s how the converter could handle it.  
Example: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/09_mixin_guards/05_conditional_mixins.less), [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/09_mixin_guards/05_conditional_mixins.scss).

## 10 CSS Guards  
Guards can also be applied to css selectors in Less. It is also possible to group them, if the guard is applied to the parent selector.  
In Sass, the approach would be a simple `@if` statement around the selector(s).  
See examples:  
- simple css guard: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/10_css_guards/01_css_guard.less) - [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/10_css_guards/01_css_guard.scss)
- guard grouping: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/10_css_guards/02_grouping_css_guards.less) - [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/10_css_guards/02_grouping_css_guards.scss)

## 11 Loops
> In Less a mixin can call itself. Such recursive mixins, when combined with [Guard Expressions](http://lesscss.org/features/#mixin-guards-feature) and [Pattern Matching](http://lesscss.org/features/#mixins-parametric-feature-pattern-matching), can be used to create various iterative/loop structures.  
([Less feature documentation](http://lesscss.org/features/#loops-feature))

In Sass, there are multiple control directives available. However, the recursive characteristic of this feature can be preserved by applying an if statement inside the mixin and calling itself with changed incremented/decremented argument(s).  
See example: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/11_loops/01_loop.less) - [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/11_loops/01_loop.scss)

## 12 Merge
> The _merge_ feature allows for aggregating values from multiple properties into a comma or space separated list under a single property. _merge_ is useful for properties such as background and transform.  
([Less feature documentation](http://lesscss.org/features/#merge-feature))

In Sass, there is no feature, that could achieve this. However, there is a simple and elegant way to replicate this kind of behavior with a well-designed mixin.

    @mixin __l2s___merger($props, $vals) {
      @each $prop in $props {
        $attr: map-get($prop, name);
        $val: map-get($vals, $attr);
    
        @if map-get($prop, position) == before {
          #{$attr}: join(map-get($prop, value), $val, map-get($prop, separator));
        } @else {
          #{$attr}: join($val, map-get($prop, value), map-get($prop, separator));
        }
      }
    }

The mixin’s `$props` argument should be a list of maps containing several information about the merge:  

1. the CSS property,  
2. the value to be merged,  
3. the value’s position - `__l2s__merger` merges 2 lists and this parameter determines the value’s order, the accepted positions are `before` and `after`,  
5. the separator, which is either `comma` or `space`

The mixin’s `$vals` argument should be a map containing the values to be merged with the passed properties. The map’s keys should be the css properties. I thought, it may be the right choice, as passing same CSS properties wouldn’t make sense, as the latter property would always overwrite the former.  
See examples: [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/12_merge/01_comma_merge.less) - [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/12_merge/01_comma_merge.scss), [Less](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/12_merge/02_space_merge.less) - [Sass](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/12_merge/02_space_merge.scss)

Another thing, that should be considered, is the possibility of naming collision formation. Therefore, a prefix should be used in the names of all variables and mixins that will have been generated by the converter. These variables and mixins would play a supportive role in the resulting Sass script, thus enabling us to correctly translate/convert all the unsupported Less features. The default prefix should be `__l2s__`, which, of course, should be possible to change by a parameter from the command line.

## 13 Parent Selectors  
The parent selectors work absolutely the same way in both languages with one exception only.  
This exception can be seen on line 8 of [Less example file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/13_parent_selectors/01_multiple_%26.less) and the solution to this difference on lines 2 and 9 of [Sass example file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/13_parent_selectors/01_multiple_%26.scss).  
The solution is very simple. If multiple consequent parent selectors are detected, all parent selectors following the first one should be replaced by an interpolation. In Sass, it is possible, to save the parent selector’s value into a variable.

Parent selector example files:  
- Multiple &s: [Less file1](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/13_parent_selectors/01_multiple_%26.less) - [Sass file1](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/13_parent_selectors/01_multiple_%26.scss), [Less file2](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/13_parent_selectors/02_multiple_%26_with_ancestor.less) - [Sass file2](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/13_parent_selectors/02_multiple_%26_with_ancestor.scss)
- Changing selector order: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/13_parent_selectors/03_changing_selector_order.less) - [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/13_parent_selectors/03_changing_selector_order.scss)
- Combinatorial explosion: [Less file](https://github.com/vecerek/less2sass/blob/master/doc/examples/less/13_parent_selectors/04_combinatorial_explosion.less) - [Sass file](https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/13_parent_selectors/04_combinatorial_explosion.scss)

# Embedded functions  
There might be functions in Less, that can't be replicated in Sass with its native built-in functions. In these situations, it will be necessary to use [helper functions] (http://compass-style.org/reference/compass/helpers/) from Compass (it means an additional dependency to the project), implement a [regular function] (http://sass-lang.com/documentation/file.SASS_REFERENCE.html#function_directives) or a [custom Sass function] (http://sass-lang.com/documentation/Sass/Script/Functions.html#adding_custom_functions).  
## Misc functions  
### color  
> Parses a color, so a string representing a color becomes a color.
([Less functions] (http://lesscss.org/functions/#misc-functions-color)) 

It can be replaced by Sass's `unquote()` function, as it only unquotes the string, that is a valid color. Only difference is that it checks for the validity. If the passed string is not a valid color, an error is thrown at compiling. Question is, whether the converter should also throw an error, or it is the user's competence to check it in advance.  
Example: [Less] (https://github.com/vecerek/less2sass/blob/master/doc/examples/less/14_functions/01_misc_functions/color.less) - [Sass] (https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/14_functions/01_misc_functions/color.scss)

### image-size  
> Gets the image dimensions from a file.  
([Less functions] (http://lesscss.org/functions/#misc-functions-image-size))  

The Less' image functions are a clear example of the situation, where the Compass' [helper functions] (http://compass-style.org/reference/compass/helpers/image-dimensions/) come in handy. Compass has functions like `image-width()` and `image-height()` that can be used to replicate this Less function.  
Example: [Less] (https://github.com/vecerek/less2sass/blob/master/doc/examples/less/14_functions/01_misc_functions/image-size.less) - [Sass] (https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/14_functions/01_misc_functions/image-size.scss)

### image-width  
> Gets the image width from a file.  
([Less functions] (http://lesscss.org/functions/#misc-functions-image-width))  

See solution above.  
Example: [Less] (https://github.com/vecerek/less2sass/blob/master/doc/examples/less/14_functions/01_misc_functions/image-width.less) - [Sass] (https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/14_functions/01_misc_functions/image-width.scss)

### image-height  
> Gets the image height from a file.  
([Less functions] (http://lesscss.org/functions/#misc-functions-image-height))  

See solution above.  
Example: [Less] (https://github.com/vecerek/less2sass/blob/master/doc/examples/less/14_functions/01_misc_functions/image-height.less) - [Sass] (https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/14_functions/01_misc_functions/image-height.scss)

### convert  
> Convert a number from one unit into another.  
([Less functions] (http://lesscss.org/functions/#misc-functions-convert))   

_Compatible unit groups:_  
- length: `m`, `cm`, `mm`, `in`, `pt` and `pc`,  
- time: `s` and `ms`,  
- angle: `rad`, `deg`, `grad` and `turn`.  

_SOLUTION:_ It is possible to implement a regular Sass function using the available tools of the language to replicate the strict unit conversion in Less. However, the implementation of a custom Sass function should be taken into consideration, as it would be much more effective.  
Example: [Less] (https://github.com/vecerek/less2sass/blob/master/doc/examples/less/14_functions/01_misc_functions/convert.less) - [Sass] (https://github.com/vecerek/less2sass/blob/master/doc/examples/sass/14_functions/01_misc_functions/convert.scss)