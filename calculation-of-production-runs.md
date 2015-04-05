Sample line:

Refine:
 * Out: Mineral 50

Blueprint:
 * In: Mineral 10
 * Out: Prat 1

Main blueprint:
 * In: Mineral 100, Part 3

How many runs of refine and blueprint we have to do to satisfy building needs of main blueprint?

Building system of equations, where Refine runs is x1, and Blueprint runs is x2. Each equation for each material type:

    x1 * 50 - x2 * 10 = 100
    x1 * 0  + x2 * 1  = 3

Solving with numpy:

    >>> a = numpy.array([[50, -10], [0, 1]])
    >>> b = numpy.array([100, 3])
    >>> x = numpy.linalg.solve(a, b)
    >>> x
    array([ 2.6,  3. ])

But, this approach does not meets requirement - we can not have less resources than production needs.

And actually this is classical task for linear programming.

We need to minimize production runs:

    f = x + y

Subject to:

    x1 * -50 + x2 * 10 <= -100
    x1 * 0  + x2 * -1  <= -3

(Since, standard form for linear programming requires constraints to be in form a1x1 + a2x2 <= b, we need t0 multiply by -1 both parts of our equations x1 * 50 + x2 * -10 >= 100)

Solving with scipy:

    >>> c = [1, 1]
    >>> b = [-100, -3]
    >>> A = [[-50, 10], [0, -1]]
    >>> res = scipy.optimize.linprog(c, A, b)
    >>> res
     success: True
         fun: 5.5999999999999996
       slack: array([ 0.,  0.])
      status: 0
     message: 'Optimization terminated successfully.'
           x: array([ 2.6,  3. ])
         nit: 2

Previous approach fails for following case:

    >>> c = [1, 1]
    >>> bub = [-22222, -8000, -2444, -500]
    >>> Aub = [[-85, -107], [-34, -213], [0, -107], [-85, 0]]
    >>> from scipy.optimize import linprog
    >>> linprog(c, Aub, bub)
         nit: 7
         fun: 1.3642420526593924e-12
           x: nan
     success: False
      status: 2
     message: 'Optimzation failed. Unable to find a feasible starting point.'

Any way this approach is hard to implement with arbitrary processes with runs set manually,
following approach works, and easily support multiple manual processes with arbitrary runs set.

We include all processes into equations, but add additional constraints for manual processes:

    Minimize x + y + z subject to:
    22222 * x - 85 * y - 107 * z <= 0
    8000 * x - 34 * y - 213 * z <= 0
    2444 * x - 107 * z <= 0
    500 * x - 85 * y <= 0
    x = 10

So inequality constraints are amount of missing resources, and equality constraints - number of manually set runs. 

Solution with scipy.optimize.linprog:

    >>> c = [1, 1, 1]
    >>> Aub = [[22222, -85, -107], [8000, -34, -213], [2444, 0, -107], [500, -85, 0]]
    >>> bub = [0, 0, 0, 0]
    >>> Aeq = [[1, 0, 0]]
    >>> beq = [10]
    >>> linprog(c, Aub, bub, Aeq, beq)
         nit: 3
         fun: 2098.9169873556903
           x: array([   10.        ,    58.82352941,  2030.09345794])
     success: True
      status: 0
     message: 'Optimization terminated successfully.'
       slack: array([      0.        ,  354409.90654206,  192780.        ,       0.        ])


Works fine. But there is one problem. Linear programs output solution in real numbers, but I need integer numbers. For now, I just round them - it causes some imbalance. 
Apparently integer linear programs are considerably harder to solve!