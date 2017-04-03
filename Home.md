# **Welcome to the StraTest wiki**

This wiki page explains how to use the StraTest API and tool to manipulate, analyze and simulate event systems.
StraTest can also be used as a JAVA binding for the Z3 SMT solver and as a code generator for others SMT-Lib 2.0 standard compliant SMT solvers.

***
## Installation Procedures
Click [here](https://github.com/stratosphr/_StraTest_/wiki/StraTest-installation) for the installation procedures on Linux and Windows platforms.

***


## Using the StraTest API and JAVA binding for Z3
This section can be seen as a tutorial on how to use the StraTest API and the JAVA binding for the Z3 SMT solver.

### 1. Generating SMT-Lib 2.0 code
One of the most important features of StraTest is its ability to automatically generate SMT-Lib 2.0 code for SMT solvers from a first-order logic formula. Consider the following statement:

> There exist two integers _i_ and _j_ such that _i_ + 10 is equal to _j_ and _j_ is not equal to 10.

This statement can be expressed using the usual logical operators:

> &exist; ( i, j ) . ( i + 10 = j &and; &not; j = 10 ) )

The following, fairly straightforward JAVA code can be used to get the SMT-Lib 2.0 code corresponding to the previous statement:

```
import eventb.exprs.bool.*;
import eventb.exprs.arith.*;
import eventb.visitors.SMTLibFormatter;
import solvers.z3.Z3;

...

ABoolExpr new Exists(
    new And(
        new Equals(
            new Sum(
                new IntVariable("i"),
                new Int(10)
            ),
            new IntVariable("j")
        ),
        new Not(
            new Equals(
                new IntVariable("j"),
                new Int(10)
            )
        )
    ),
    new QuantifiedVariable(new IntVariable("i")),
    new QuantifiedVariable(new IntVariable("j"))
);

// Displays the statement using the usual logical operators
System.out.println(statement);

// Displays the SMT-Lib 2.0 code corresponding to the formula to check
System.out.println(SMTLibFormatter.format(statement));

```
Note that in order to create quantifiers such as the existential quantifier used in the above code, you must give the formula as first parameter, and give the list of quantified variables afterward, not the other way around.
If you run the code above, you should see the two following outputs:

> ∃(i, j).((((i + 10) = j) ∧ ¬((j = 10))))

> (assert (exists ((i Int) (j Int)) (and (= (+ i 10) j) (not (= j 10)))))

The first output corresponds to our statement printed using the usual logical operators (and a lot of parentheses).
The second output corresponds to the SMT-Lib 2.0 source code automatically generated and ready to be checked using Z3 for instance.

To check the satisfiability of the statement, just add the following lines to your code:
```
Z3 z3 = new Z3();
z3.setCode(statement);
System.out.println(z3.checkSAT());
```
We first create a Z3 object and set the code to check to be our statement (this can be any boolean expression constructed using any of the classes extending the abstract class `ABoolExpr`). To check the satisfiability of the formula, we just call the `checkSAT()` method of the Z3 object we just created.
The result of this call can be `SATISFIABLE` if the formula is satisfiable, `UNSATISFIABLE` if the formula is unsatisfiable, and `UNKNOWN` if the solver was not able to determine the satisfiability of the formula.