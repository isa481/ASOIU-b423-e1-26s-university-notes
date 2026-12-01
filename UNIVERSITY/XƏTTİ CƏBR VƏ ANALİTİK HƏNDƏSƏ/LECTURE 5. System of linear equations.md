#linear_algebra
# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]] 
## PARAGRAPH 5.1 ==> System of linear equations
System of m linear equations with n variables    $x_{1} , x_{2}, \dots , x_{n}$ 
is written as:
$$\begin{cases}
a_{1,2}*x_{1} + a_{1,2}*b_{2}+\dots + a_{1,n}*x_{n} = b_{1}\\
a_{2,1}*x_{1} + a_{2,2}*x_{2}+\dots +a_{2,n}*x_{n} = b_{2}\\
\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\\
a_{m,1}*x_{1} + a_{m,2}*x_{2} +\dots+ a_{m,n}*x_{n} = b_{m}

\end{cases}
$$
- The matrix $A=\begin{pmatrix} a_{1,1} & a_{1,2} &\dots & a_{1,n}\\ a_{2,1} & a_{2,2} & \dots & a_{2,n}\\ \dots &\dots &\dots& \dots \\ a_{m,1} & a_{m,2} & \dots & a_{m,n} \end{pmatrix}$ is called **==🔵coeficient==**
matrix of the system.
- The matrix $A=\begin{pmatrix} a_{1,1} & a_{1,2} &\dots & a_{1,n} & | & b_{1} \\ a_{2,1} & a_{2,2} & \dots & a_{2,n} & | &  b_{2}\\ \dots &\dots &\dots& \dots& | &\dots \\ a_{m,1} & a_{m,2} & \dots & a_{m,n} & | & b_{m} \end{pmatrix}$ is called **==🟣argumented(genişlnmiş)==** matrix
- $b_{1},b_{2}\dots,b_{m}$ are free terms 
The set of all solution of linear system is called solution of the system Theroem. 
- The linear system has one of the following exclusive conclusions:
	1. NO solutions
	2. UNIQUE solutions
	3. INFINTELY MANY solutions

The linear system is said to be consistent if it has ***at least*** one solution. The linear system is said to be inconsistent if it has no solution.
- There are three methods for solution of linear system:
	1. Gramer's rule.
	2. Matrix Representation Method 
	3. Gauss Method

## PARAGRAPH 5.2  ==> Gramer's rule
Consider the linear system given as :
$$\begin{cases}
a_{1,1}*x_{1}+a_{1,2}*x_{2}+a_{1,3}*x_{3}=b_{1}\\
a_{2,1}*x_{1}+a_{2,2}*x_{2}+a_{2,3}*x_{3}=b_{2}\\
a_{3,1}*x_{1}+a_{3,2}*x_{2}+a_{3,3}*x_{3}=b_{3}\\
\end{cases}

$$
$$
\triangle
=
\begin{bmatrix}
a_{1,1} & a_{1,2} & a_{1,3}\\
a_{2,1} & a_{2,2} & a_{2,3}\\
a_{3,1} & a_{3,2} & a_{3,3}
\end{bmatrix}\\
\\
\triangle_{1} =
\begin{bmatrix}
b_{1} & a_{1,2} & a_{1,3}\\
b_{2} & a_{2,2} & a_{2,3}\\
b_{3} & a_{3,2} & a_{3,3}
\end{bmatrix}\\
\\
\triangle_{2}=
\begin{bmatrix}
a_{1,1} & b_{1} & a_{1,3}\\
a_{2,1} & b_{2} & a_{2,3}\\
a_{3,1} & b_{3} & a_{3,3}
\end{bmatrix}\\
\\
\triangle_{3} = 
\begin{bmatrix}
a_{1,1} & a_{1,2} & b_{1}\\
a_{2,1} & a_{2,2} & b_{2}\\
a_{3,1} & a_{3,2} & b_{3}
\end{bmatrix}\\
\\
x_{1}=\frac{\triangle_{1}}{\triangle},\quad
x_{2}=\frac{\triangle_{2}}{\triangle},\quad
x_{3}=\frac{\triangle_{3}}{\triangle} 
$$
***These formulas are called Crammer's formulas*** 

## PARAGRAPH 5.3 Matrix Representation Method
Consider the linear system given as :
$$\begin{cases}
a_{1,1}*x_{1}+a_{1,2}*x_{2}+a_{1,3}*x_{3}=b_{1}\\
a_{2,1}*x_{1}+a_{2,2}*x_{2}+a_{2,3}*x_{3}=b_{2}\\
a_{3,1}*x_{1}+a_{3,2}*x_{2}+a_{3,3}*x_{3}=b_{3}\\
\end{cases}

$$
Where $A=\begin{pmatrix} a_{1,1} & a_{1,2} & a_{1,3} \\ a_{2,1} & a_{2,2} &a_{2,3} \\ a_{3,1} & a_{3,2} & a_{3,3} \end{pmatrix}$  is **coefficient** $X=\begin{pmatrix} x_{1}\\ x_{2} \\ x_{3} \end{pmatrix}$ **variable matrix**      
$B=\begin{pmatrix}b_{1}\\ b_{2}\\ b_{3} \end{pmatrix}$ is **Matrix of free terms.** Then we get matrix equation $A*X=B$
If A matrix has inverse matrix, then we multiply both sides by inverse matrix:
$$
A^{-1}*A*X=A^{-1}*B ==>(A^{-1}*A\quad is\quad identify\quad matrix)\\
I*X=A^{-1}*B===>X=A^{-1}*B$$ 
## PARAGRAPH 5.4 Gauss' Method
Let a linear system :
$$
\begin{cases}
a_{1,1}*x_{1}+a_{1,2}*x_{2}+a_{1,3}*x_{3}=b_{1}\\
a_{2,1}*x_{1}+a_{2,2}*x_{2}+a_{2,3}*x_{3}=b_{2}\\
a_{3,1}*x_{1}+a_{3,2}*x_{2}+a_{3,3}*x_{3}=b_{3}\\
\end{cases}

$$
Arugmented matrix of this system is:
$$
\tilde{A}=
\begin{pmatrix}
a_{1,1} & a_{1,2} & a_{1,3} &|b_{1}\\
a_{2,1} & a_{2,2} & a_{2,3}&|b_{2}\\
a_{3,1} & a_{3,2} & a_{3,3}&|b_{3}
\end{pmatrix}
$$
***First step***:Consider $a\neq0$ the multiply first row elements ny corresponding numbers (==🟢**uygun nomreler**==) (such as $-\frac{a_{2,1}}{a_{1,1}},\quad -\frac{a_{3,1}}{a_{1,1}}$) and add to the corresponding second row and third row and eleminate $a_{2,1}$ and $a_{3,1}$ We get:
$$
\tilde{A}=
\begin{pmatrix}
a_{1,1} & a_{1,2} & a_{1,3} &|b_{1}\\
0 & a_{2,2}^{(1)} & a_{2,3}^{(1)}&|b_{2}^{(1)}\\
0 & a_{3,2}^{(1)} & a_{3,3}^{(1)}&|b_{3}^{(1)}
\end{pmatrix}
$$
***Second step***: Let $a_{2,2}^{(1)}\neq0$  .We multiply second row elements by corresponding number ($-\frac{a_{(3,2)}^{(1)}}{a_{(2,2)}^{(1)}}$) and with third row. We get:

$$
\tilde{A}=
\begin{pmatrix}
a_{1,1} & a_{1,2} & a_{1,3} &|b_{1}\\
0 & a_{2,2}^{(1)} & a_{2,3}^{(1)}&|b_{2}^{(1)}\\
0 & 0 & a_{3,3}^{(2)}&|b_{3}^{(2)}
\end{pmatrix}
$$
We get triangle matrix.Now we will write this matrix as a system.
$$
\begin{cases}
a_{1,1}*x_{1}+a_{1,2}*x_{2}+a_{1,3}*x{3}=b_{1}\\
a_{2,2}^{(1)}*x_{2}+a_{2,3}^{(1)}*x_{3}=b_{2}^{(1)}\\
a_{3,3}^{(2)}=b_{3}^{(2)}
\end{cases}
$$
From the last equation we find $x_{3}$.Subssitituting $x_{3}$ into second equation we find $x_{2}$.Substituting $x_{2}$, $x_{3}$ into first equation we find $x_{1}$. 
**This method called Guass' method**
