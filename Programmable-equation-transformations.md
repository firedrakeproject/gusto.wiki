It transpires that people would like to be able to write (weak) equations, and then apply transformations to them before using them in Firedrake variational solvers. Examples of such transforms include:

* Applying SUPG to some or all terms.
* Applying one of several time stepping schemes.

These transformations conceive of a an equation as a sum of terms, and the transformations are applied selectively to terms. There are therefore two problems. First, deciding which transformations are applicable to each term, and second, applying those transformations. The second is actually a solved problem in the sense that the transformations involved can all be encoded by UFL multifunctions, and indeed mostly by using `replace`. The first requires a little thought.

Let us define an `Equation` class which will be a sum of terms. Each of these terms is a form (noting that forms are closed over addition) which carries one or more labels. A label is an object containing key, value pair where value defaults to `True`. This enables labels which are essentially independent flags, but also mutually exclusive sets (same key, different values). The latter facilitates support for mutually incompatible options such as the way a term should be mapped to the time stepping scheme.

Labels and equations also need to support various operations which will enable reasoning about the equations by setting labels based on existing label values. Consider the following:
```python
mass = Label("mass")
advection = Label("advection")
diffusion = Label("diffusion")
m = <mass form>
a = <adf_form>
d = <diff_form>
eq = mass(m) + advection(a) + diffusion(d)
```
These operations are defined as follows:
1. Calling a `Label` on a `Form` produces a `Term` encoding that form and that label.
2. Calling a `Label` on a `Term` produces a new `Term` with the label added to the existing set.
3. The sum of two `Terms` or a `Term` and an `Equation` is an `Equation` with the corresponding terms.
4. `Label` should also have a `remove` method such that calling `l.remove(t)` returns a new `Term` with label `l` removed.

Note in every case that operations return new objects. It is an important rule of computer symbolic algebra that you *never* change symbolic objects.

## Label transformations.

The point of labelling terms is to enable reasoning to eventually determine which terms to apply. Let's take a simple example which labels terms for a time stepper:
```python
eq = eq.
```