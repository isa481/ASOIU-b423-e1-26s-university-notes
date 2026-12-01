#linear_algebra 
# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]]
## Paragraph 7.1 Quadratic form
Let the variables $x_{1}, x_{2}, x_{3}, \dots,x_{0}$ be given assume that all possible paired products $x_{i},x_{j}$ compose the sum:
$$
\sum_{i=1}^{n}\sum_{j=1}^{n}a_{i,j}*x_{i}*x_{j}
$$
Where $a_{i,j}$ are coefficients sum is called quadratic form and denoted by $L(x_{1},x_{2},\dots,x_{n})$ or $F(x_{1},x_{2},\dots,x_{n})$ 
$$
L(x_{1},x_{2},\dots,x_{n})=\sum_{i=1}^{a}\sum_{j=1}^{b}*a_{i,j}*x_{i}*x_{j}
$$ 
------------------------------

If n = 2, then Quadratic form can be found as 
$$
b(x_{1},x_{2}) = \sum_{i=1}^{2}\sum_{j=1}^{2}* {a_{i,j}}*x_{i,j} = a_{1,1}*x^{2}_{2} + \textcolor{blue}{a_{1,2}}*\textcolor{red}{x_{1}*x_{2}}+\textcolor{blue}{a_{2,1}}*\textcolor{red}{x_{2}*x_{1}}+a_{2,2}*x_{2}^{2}\\
a_{1,2} = a_{2,1} \quad \quad \quad \quad \quad x_{2}*x_{1}=x_{1}*x_{2}
$$
In quadratic form $a_{i,j} = a_{j,i}$  
$$
A=
\begin{pmatrix}
a_{1,1} & a_{1,2}\\
a_{1,2} & a_{2,2} 
\end{pmatrix}

$$
The matrix of quadratic form is ==🔵symmetric matrix== 
$$
L(x_{1},x_{2})=4x^{2}_{1}+12x_{1}x_{2}+7x^{2}_{2} =====> 
A=
\begin{pmatrix}
4 & 6\\
6 & 7
\end{pmatrix}
$$
---------------------------

If n = 3 then quadratic form :
$$
L(x_{1},x_{2},x_{3})=a_{1,1}*x_{1}^{2}+a_{2,2}*x^{2}_{2}+a_{3,3}*x_{3}^{2}+2a_{1,2}*x_{1}x_{2}+2a_{1,3}*x_{1}x_{3}+2a_{2,3}*x_{2}x_{3}\\
\\
A=\begin{pmatrix}
a_{1,1} & a_{1,2} & a_{1,3}\\
a_{2,1} & a_{2,2} & a_{2,3}\\
a_{3,1} & a_{3,2} & a_{3,3}
\end{pmatrix}
$$
Example: Matrix Quadratic form
$$
L(x_{1},x_{2},x_{3})= -x_{2}^{2}+x_{3}^{2}+17x_{1}^{2}-10x_{1}x_{2}+18x_{2}x_{3}+22x_{1}x_{3}\\
\\
A = \begin{pmatrix}
17 & -5 & 11\\
-5 & -1 & 9 \\
11 & 9 & 1
\end{pmatrix}
$$
-------------------

**==🔴Task 1.    Find the matrix of the quadratic form  ==**
$$
L_{1}=x_{3}^{2}-x_{1}^{2}-x_{4}^{2}+17x_{1}x_{2}+15x_{5}^{2}-10x_{2}x_{5}+22x_{1}x_{4}+18x_{1}x_{3}+70x_{2}x{5}+20x_{2}x_{4}
$$
**==🔵SOLUTION:==**
$$
A=\begin{pmatrix}
-1 & 8,5 & 9 & 11 & -5\\
8,5 & 0 & 0 & 0 & 35\\
9 & 0 & 1 &10 & 0\\
11 & 0 & 10 & -1 & 0\\
-5 & 35 & 0 & 0 & 15
\end{pmatrix}
$$
---------------------------
Matrix form for Quadratic for $L=X^{T}*A*X$ , where $X$ is **variable matrix**, $A$ is **matrix of Quadratic form** ,$X^T$ is **transpose  matrix of variable matrix**. 
$$
L(x_{1},x_{2},\dots,x_{n})=\begin{pmatrix} x_{1}&x_{2} &\dots &x_{n} \end{pmatrix} *\begin{pmatrix} a_{1,1} & a_{1,2} & \dots & a_{1,n}\\ a_{2,1} & a_{2,2} & \dots &a_{2,n}\\ \dots &\dots &\dots &\dots\\ a_{1,n} & a_{1,n} & \dots & a_{1,n} \end{pmatrix} * \begin{pmatrix}x_{1} \\ x_{2}\\ \dots \\ x_{n} \end{pmatrix}
$$
------
Canonical form of Quadratic form $a_{i,j}=0$ ,then $i\neq j$ 
$$
L(x_{1},x_{2},\dots,x_{n}=a_{1,1}x_{1}^{2}+a_{2,2}x_{2}^{2}+a_{n,n}x_{n}^{2}=
\sum^{n}_{i=1}a_{i,i}x_{i}^{2}
$$
----
**==🔴Task 3.   Reduce quadratic form to Canonical==**
$L(x_{1},x_{2})=27x^{2}_{1}-10x_{1}x_{2}+3x_{2}^{2}$ 

**==🔵SOLUTION==**
$$
A= \begin{pmatrix} 27 & -5 \\ -5 & 3 \end{pmatrix}\\
\\
\begin{bmatrix} 27 -\lambda & -5 \\ -5 & 3-\lambda \end{bmatrix}=0\\
\\
(27-\lambda)(3-\lambda)-25=0\\

\lambda_{1}=28 \quad \quad \lambda_{2}=2
\\
\\
L(x_{1},x_{2})=28x_{1}^{1,2}+2x_{2}^{1,2}
$$
---
Quadratic form is called ==🟡positive(negative)== defined if all elements are ==🟡positive(negative)== 
($L_{1}=(x_{1},x_{2},\dots,x_{n})>0$)($L_{1}=(x_{1},x_{2},\dots,x_{n})<0$)

**==🟢THEOREM 1.==** Quadratic form is **==🔴positive==** defined(**==🔴negative==** defined) if characteristic numbers are **==🔴positive==** (**==🔴negative==**)

**==🟢THEOREM 2.(Sylevestr)==** 
- Quadratic form is positive defines by all leading minors are positive:
$\Delta_{1}>0;\Delta_{2}>0;\Delta_{n}>0$   
- Quadratic form is negative defines:
$\Delta_{1}<0;\Delta_{2}>0;\Delta_{3}<0;\Delta_{4}>0$

+;+;+;+ --->  Positive
+;-;+:-  --->   Negative
        ------
+;+;-;-              |
+;+;+;-              |-------\   INDEFINITE
+;-;+;+              |-------/   
-;-;+;+              |
        ------

**==🔴Task 4. Research quadratic form is sign definite ==**
$L(x_{1},x_{2},x_{3})=-2x_{1}^{2}-10x_{1}x_{2}+12x_{2}x_{3}+18x_{1}x_{3}-2x_{3}^{2}-3x_{2}^{2}$ 

**==🔵SOLUTION:==** 
$$
A=\begin{pmatrix} -2 & -5 & 9 \\ -5 & -3 & 6 \\ 9 & 6 & -7 \end{pmatrix}\\ \\
\Delta_{1}=(-2)<0 \\ \\
\Delta_{2}=\begin{bmatrix} -2 & -5 \\ -5 & -3  \end{bmatrix}<0 \\ \\
\Delta_{3}=\begin{bmatrix} -2 & -5 & 9 \\ -5 & -3 & 6 \\ 9 & 6 & -7 \end{bmatrix}<0 \\\\
- \quad-\quad- 
$$
