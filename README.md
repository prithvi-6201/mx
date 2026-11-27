# Mathematics for Computing - Maxima Practicals

**Course:** B.Sc. (H) Computer Science (Semester 1)  
**Software:** Maxima (wxMaxima)

## Index

| No. | Aim | Code |
| :---: | :--- | :---: |
| 01 | Create and transform vectors and matrices (transpose & conjugate transpose) | [View Code](#practical-1) |
| 02 | Generate echelon form of a matrix and find its rank | [View Code](#practical-2) |
| 03 | Find cofactors, determinant, adjoint, and inverse of a matrix | [View Code](#practical-3) |
| 04 | Solve homogeneous & non-homogeneous systems using Gauss elimination | [View Code](#practical-4) |
| 05 | Solve homogeneous system using Gauss-Jordan method | [View Code](#practical-5) |
| 06 | Generate basis of column, null, row, and left null space | [View Code](#practical-6) |
| 07 | Check linear dependence, linear combination, and transition matrix | [View Code](#practical-7) |
| 08 | Find orthonormal basis using Gram-Schmidt process | [View Code](#practical-8) |
| 09 | Check diagonalizability, eigenvalues, and verify Cayley-Hamilton theorem | [View Code](#practical-9) |
| 10 | Coding and decoding of messages using nonsingular matrices | [View Code](#practical-10) |
| 11 | Compute Gradient of a scalar field | [View Code](#practical-11) |
| 12 | Compute Divergence of a vector field | [View Code](#practical-12) |
| 13 | Compute Curl of a vector field | [View Code](#practical-13) |

---

### Practical 1
**Aim:** Create and transform vectors and matrices (transpose and conjugate transpose).
```maxima
A: matrix([3, 1 + 2*%i], [5 - %i, 4]);
transpose(A);
ctranspose(A);
v: matrix([2], [7], [9]);
transpose(v);
```

### Practical 2
**Aim:** Generate the matrix into echelon form and find its rank.
```maxima
M: matrix([2, 1, 3, 4], [4, 2, 6, 8], [1, 3, 2, 5]);
echelon(M);
rank(M);
```

### Practical 3
**Aim:** Find cofactors, determinant, adjoint, and inverse of a matrix.
```maxima
A: matrix([2, 1, 0], [1, 3, 2], [0, 1, 1]);
(-1)^(1+2)*determinant(minor(A, 1, 2));
determinant(A);
adjoint(A);
invert(A);
```

### Practical 4
**Aim:** Solve a system of homogeneous and non-homogeneous equations using Gauss elimination method.
```maxima
eqs: [2*x + y - z = 3, x + 3*y + 2*z = 13, 3*x - y + z = 2];
M: augcoefmatrix(eqs, [x, y, z]);
triangularize(M);
linsolve(eqs, [x, y, z]);

hom: [x + y + z = 0, 2*x - y + 3*z = 0, x + 2*y - z = 0];
triangularize(augcoefmatrix(hom, [x, y, z]));
linsolve(hom, [x, y, z]);
```

### Practical 5
**Aim:** Solve a system of homogeneous equations using the Gauss-Jordan method.
```maxima
M: augcoefmatrix([x + y + 2*z - w = 0, 2*x + y - z + w = 0, x + 2*y + 5*z - 3*w = 0], [x, y, z, w]);
M: echelon(M);
M[1]: M[1] - M[1,2]*M[2];
M;
linsolve([x + y + 2*z - w = 0, 2*x + y - z + w = 0, x + 2*y + 5*z - 3*w = 0], [x, y, z, w]);
```

### Practical 6
**Aim:** Generate basis of column space, null space, row space, and left null space of a matrix.
```maxima
A: matrix([1, 2, 3], [2, 4, 6], [1, 3, 4], [0, 1, 1]);
columnspace(A);
columnspace(transpose(A));
nullspace(A);
nullspace(transpose(A));
```

### Practical 7
**Aim:** Check linear dependence of vectors, generate a linear combination, and find the transition matrix.
```maxima
v1: [1, 0, 2, 1]$
v2: [0, 1, 1, 2]$v3: [1, 1, 3, 3]$
rank(matrix(v1, v2, v3));
3*v1 - 2*v2 + v3;
B: matrix([1, 2], [1, 3])$C: matrix([2, 1], [1, 1])$
P: invert(C) . B;
```

### Practical 8
**Aim:** Find the orthonormal basis of a given vector space using the Gram-Schmidt orthogonalization process.
```maxima
load(eigen)$
W: gramschmidt([[1, 0, 1], [1, 1, 0], [0, 1, 1]]);
map(lambda([u], ratsimp(u/sqrt(u.u))), W);
```

### Practical 9
**Aim:** Check diagonalizability, find eigenvalues/eigenvectors, and verify the Cayley-Hamilton theorem.
```maxima
A: matrix([1, 2, 0], [0, 2, 1], [0, 0, 3]);
eigenvalues(A);
eigenvectors(A);
p: expand(charpoly(A, x));
A^^3 - 6*A^^2 + 11*A - 6*ident(3);
```

### Practical 10
**Aim:** Coding and decoding of messages using nonsingular matrices.
```maxima
msg: "Linear Algebra is fun"$
codes: map(cint, charlist(msg));
K: matrix([1, 0, 1], [0, 1, 1], [0, 0, 1]);
B: genmatrix(lambda([i, j], codes[3*(j-1)+i]), 3, 7);
E: K . B;
D: invert(K) . E;
simplode(map(ascii, flatten(args(transpose(D)))));
```

### Practical 11
**Aim:** Compute Gradient of a scalar field.
```maxima
f: x^3*y + 2*y*z^2 - x*z;
g: [diff(f, x), diff(f, y), diff(f, z)];
subst([x=1, y=2, z=1], g);
```

### Practical 12
**Aim:** Compute Divergence of a vector field.
```maxima
F: [x^2*y, y^2*z, z^2*x];
divF: diff(F[1], x) + diff(F[2], y) + diff(F[3], z);
subst([x=1, y=1, z=2], divF);
```

### Practical 13
**Aim:** Compute Curl of a vector field.
```maxima
G: [x*y, y*z, z*x];
[diff(G[3], y) - diff(G[2], z), diff(G[1], z) - diff(G[3], x), diff(G[2], x) - diff(G[1], y)];
```
