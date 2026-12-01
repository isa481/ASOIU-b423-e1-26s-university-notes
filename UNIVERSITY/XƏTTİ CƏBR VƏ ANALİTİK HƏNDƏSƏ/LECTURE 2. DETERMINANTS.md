# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]] 
#linear_algebra 
Every square matrix has associated  with it scalar called its determinant.Determinant of the square matrix is denoted by $\Delta$ or det A or |A|.
### 2.1.1 Determinant of $1^{st}$ order.
Determinant of the $1^{st}$ order of square matrix A is the  scalar by |A| = |$a_{1,1}$| = |$a_{1,1}$|
Example : |10| = 10
### 2.1.2 Determinant of $2^{nd}$ order.
Determinant of the $2^{nd}$ order of square matrix A is the scalar by 
$$
|A| =
\begin{bmatrix} 
\color{red}{a_{1,2}} & \color{blue}a_{1,2} \\ 
\color{blue}a_{2,1} & \color{red}a_{2,2}
\end{bmatrix} 
\implies
|A| = \color{red}{a_{1,2}} * \color{red}a_{2,2} \quad -\quad \color{blue}a_{2,1}*\color{blue}a_{1,2} 
$$

Example:
$$
|A| =
\begin{bmatrix} 
\color{red}{7} & \color{blue}2 \\ 
\color{blue}5 & \color{red}4
\end{bmatrix} 
\implies
|A| = \color{red}7 * \color{red}4 \quad \color{white}-\quad \color{blue}5*\color{blue}2 \color{white} = 28 - 10 = 18
$$
### 2.1.3 Determinant of $3^{rd}$ order is the scalar the defined by 
First Method:
***In plus:***
$$
 |A| =
 \begin {bmatrix}
 \color{red}a_{1,1} & \color{blue}a_{1,2} & \color{green}a_{1,3} \\
 \color{green}a_{2,1} & \color{red}a_{2,2} & \color{blue}a_{2,3} \\
 \color{blue}a_{3,1} & \color{green}a_{3,2} & \color{red}a_{3,3} \\
 
 \end{bmatrix}
 \implies 
 \color{red}a_{1,1} * \color{red}a_{2,2} * \color{red}a_{3,3} \color{white} \quad + \color{blue}a_{1,2} * \color{blue}a_{2,3} * \color{blue}a_{3,1} \color{white} \quad +  \color{green}a_{1,3} * \color{green}a_{3,2} *\color{green}a_{2,1}
  $$
  ***In minus:***
   $$
   |A| =
 \begin {bmatrix}
 \color{blue}a_{1,1} & \color{green}a_{1,2} & \color{red}a_{1,3} \\
 \color{green}a_{2,1} & \color{red}a_{2,2} & \color{blue}a_{2,3} \\
 \color{red}a_{3,1} & \color{blue}a_{3,2} & \color{green}a_{3,3} \\
 
 \end{bmatrix}
 \implies 
 \color{red}a_{1,3} * \color{red}a_{2,2} * \color{red}a_{3,1} \color{white} \quad - \color{blue}a_{1,1} * \color{blue}a_{2,3} * \color{blue}a_{3,2} \color{white} \quad -  \color{green}a_{1,3} * \color{green}a_{3,1} *\color{green}a_{3,3}
  $$
  ***RESULT:***
$$
|A| = \color{red}a_{1,1} * \color{red}a_{2,2} * \color{red}a_{3,3} \color{white} \quad + \color{blue}a_{1,2} * \color{blue}a_{2,3} * \color{blue}a_{3,1} \color{white} \quad +  \color{green}a_{1,3} * \color{green}a_{3,2} *\color{green}a_{2,1} \quad - \color{red}a_{1,3} * \color{red}a_{2,2} * \color{red}a_{3,1} \color{white} \quad - \color{blue}a_{1,1} * \color{blue}a_{2,3} * \color{blue}a_{3,2} \color{white} \quad -  \color{green}a_{1,3} * \color{green}a_{3,1} *\color{green}a_{3,3}
$$

## LECTURE 2.2 ---------> Proporites of determinants
Properites help us calculate some differs quickly
### LECTURE 2.2.1 
If all elements of row or column consistany zero determinant of this matrix equal to zero
For example:
$$ 
\begin{bmatrix}
1 & 2 & 3 \\
\color{red}{0} & \color{red}{0} & \color{red}{0}\\ 
4 & 5 & 6
\end{bmatrix}
\quad=\quad 0
$$
***OR***
$$ 
\begin{bmatrix}
-1 & \color{red}{0} & 7 \\
-2 & \color{red}{0} & 6 \\
5 & \color{red}{0} & -3 
\end{bmatrix}
\quad = \quad 0 
$$
### LECTURE 2.2.2 
The determinant of square  matrix is equal to zero if it has two identical rows or columns
For example:
$$
\begin{bmatrix}
\color{red}{1} & \color{red}{2} & \color{red}{3}\\
4 & 5 & 6 \\
\color{red}{1} & \color{red}{2} & \color{red}{3}\\
\end{bmatrix}
\quad = \quad 0
$$
or
$$
\begin{bmatrix}
\color{red}{8} & 1 & \color{red}{8}\\
\color{red}{5} & 2 & \color{red}{5}\\
\color{red}{2} & -3 & \color{red}{2}
\end{bmatrix}
\quad = \quad 0

$$
### LECTURE 2.2.3 
The determinant is equal to zero if it has two proportional(==Mütənasib==) rows or columns.
For Example :
$$
\begin{bmatrix}
\color{red}{1} & \color{red}{2} & \color{red}{3}\\
\color{red}{4} & \color{red}{8} & \color{red}{12}\\
5 & 7 & 9
\end{bmatrix}
\quad = \quad 
0
$$
or
$$
\begin{bmatrix}
\color{red}{1} & \color{red}{-5} & 8 \\
\color{red}{2} & \color{red}{-10} & 9 \\
\color{red}{3} & \color{red}{-15} & 7
\end{bmatrix}
\quad = \quad
0
$$
### LECTURE 2.2.4
The determinant of  the square matrix A is equal to transpose the determinant of their matrix
For example 
$$
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9 
\end{bmatrix}
\quad = \quad 
\begin{bmatrix}
1 & 4 & 7 \\
2 & 5 & 6 \\
3 & 6 & 9 
\end{bmatrix}
$$
### LECTURE 2.2.5 
Interchanging two rows or two columns in determinant is equal to multipliying the determinant by -1
For example:
$$
\begin{bmatrix}
1 & 2 & 3 \\ 
4 & 5 & 6 \\
7 & 8 & 9 
\end{bmatrix}
\quad = \quad -
\begin{bmatrix}
7 & 8 & 9 \\
4 & 5 & 6 \\
1 & 2 & 3 
\end{bmatrix}
$$
### LECTURE 2.2.6
Multiplying scalar k to the determinant of square matrix is equal to multiplying this scalar k to the any row or any column wo their detemination
For example:
$$
5 \quad*\quad  
\begin{bmatrix}
\color{red}{1} & \color{red}{2} & \color{red}{3}\\
4 & 5 & 6 \\
7 & 8 & 9 
\end{bmatrix}
\quad = \quad
\begin{bmatrix}
\color{red}{5} & \color{red}{10} & \color{red}{15}\\
4 & 5 & 6 \\
7 & 8 & 9 
\end{bmatrix}
$$
### LECTURE 2.2.7 
$$
\begin{bmatrix}
k \quad * \quad A
\end{bmatrix}
=
k^{n*n}
*
\begin{bmatrix}
A
\end{bmatrix}
======> for\quad n*n \quad square \quad  matrix
$$
For example: 
$$ 
\begin{bmatrix}
3 & 6 & 12 \\
-9 & -15 & -21 \\
-3 & -18 & -12
\end{bmatrix}
\quad = \quad 3^{3}
*
\begin{bmatrix}
1 & 2 & 4 \\
-3 & -5 & -7 \\
-1 & -6 & -4
\end{bmatrix}
$$
Another example:
$$
\begin{bmatrix}
7 & -21 & 14 \\
10 & 50 & 20 \\
4 & 8 & -12 
\end{bmatrix}
\quad = \quad
7*10*4 \quad * \quad 
\begin{bmatrix}
1 & -3 & 2 \\
1 & 5 & 2 \\
1 & 2 & -3 
\end{bmatrix}
$$
## LECTURE 2.3 -------------> MINOR AND COFACTORS
### LECTURE 2.3.1  MINORS
Minor of the element $a_{ij}$ of the square matrix A is the determinant of submatrix created by dele $i^{th}$ row and $j^{th}$ column.
For Example :
1.Find minor of element $a_{2,3}$ from the matrix $\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$
Solution:         $M_{2,3} = \begin{bmatrix} 1,2 \\ 7,8 \end{bmatrix}$
### LECTURE 2.3.2  COFACTORS
Cofactor $C_{i,j}$ of the element $a_{i,j}$ of the square matrix . A can be found as:$$ C_{i,j} = (-1)^{i+j} * M_{y}$$
For example:
Find the cofactor of the element $a_{2,1}$ from matrix $A=\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$ .
Solution:
$$ C_{2,1}= -1^{2+1} * \begin{bmatrix} 2,3 \\ 8,9 \end{bmatrix} = -(18-24) = 6$$
Theorem (Laplas)
The determinant of square matrix is equal to some of the products  of the elements of any row or any colmuns with their cofactor 
$$
\Delta = a_{i,1}*C_{i,1} + a_{i,2}*C_{i,2}+\dots+a_{i,n}*C_{i,n}$$ 

