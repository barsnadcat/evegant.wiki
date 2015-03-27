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
