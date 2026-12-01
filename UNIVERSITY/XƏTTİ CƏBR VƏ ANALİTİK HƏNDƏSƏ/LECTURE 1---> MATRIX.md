[[Xətti cəbr və Analitik həndəsə (roadmap)]]

# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]] 
## 1.1 MATRIXES 
#linear_algebra
Matrix is a rectengular array of real numbers.Individually on the matrix are called enteries (elements).Matrixes written like this 
$$ 
\begin{pmatrix}
a_{1,1} & a_{1,2} & a_{1,n} \\
a_{2,1} & a_{2,2} & a_{2,n}\\
\cdots & \cdots & \cdots & \\
a_{m,1} & a_{m,2} & a_{m,n}
\end{pmatrix}
$$
Where  m is number of rows , n is number o columns
**==For example:==**
$$
A_{2,3}=\begin{pmatrix}
1 , 2, 3 \\
4 , 5, 6
\end{pmatrix}
$$

### Type of Matrix
#### 1.1.1Square Matrix when m=n the matrix called squares

==**FOR EXAMPLE:**==


$$
 \begin{pmatrix}
 a_{1,1} & a_{1,2} & a_{1,n} \\
 a_{2,1} & a_{2,2} & a_{2,n} \\
 \cdots & \cdots & \cdots \\
 a_{n,1} & a_{n,2} & a_{n,n} \\
 
 \end{pmatrix}
 $$ 
Square matrix of  $n^{th}$ order.
#### 1.1.2.Diaqonal Matrix 
$$
D = \begin{pmatrix}
a_{1,1} & 0 & 0 \\
0 & a_{1,2} & 0 \\
0 & 0 & a_{1,3}
\end{pmatrix}
$$

**==FOR EXAMPLE:==**
$$
D = \begin{pmatrix}
2 & 0 & 0 \\
0 & 5 & 0 \\
0 & 0 & -7
\end{pmatrix}
$$
#### 1.1.3.Idenity matrix
$$
D = \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$  This is identity matrix of $4^{th}$.
#### 1.1.4.Zero matrix
 $$
 \begin{pmatrix}
 0 & 0 & 0 \\
 0 & 0 & 0 \\
 \cdots & \cdots & \cdots \\
 0 & 0 & 0 \\
 
 \end{pmatrix}
 $$

## 1.2 Operation on matrix
### 1.2.1 Addition 
Sum of matrixes of the *same* sizes  is matrix: $$ C=A+B $$or $$ c_{ij}=a_{ij}+b_{ij} $$
**FOR EXAMPLE:**
$$ 
A=\begin{pmatrix}
 1 & 2 & 3 \\
 4 & 5 & 6 \\ 
 \end{pmatrix}
 \quad 
 B=\begin{pmatrix}
 2 & 0 & -3\\
 7 & 5 & -10
 \end{pmatrix}
 \quad 
 ==========>
 C=A+B=\begin{pmatrix}
 1 & 2 & 3 \\
 4 & 5 & 6 \\ 
 \end{pmatrix}
 +
 \begin{pmatrix}
 2 & 0 & -3\\
 7 & 5 & -10
 \end{pmatrix}
 =\begin{pmatrix}
 3 & 2 & 0 \\
 11 & 10 & 11
 \end{pmatrix}
 $$

## 1.2.2 Scalar Multiplication  
Scalar Multiplication of the number k to matrix A:
$$ B = k * A
\quad
or
\quad
b_{ij} = a_{ij} * k
$$
**FOR EXAMPLE:**
$$ 
A = \begin{pmatrix}
1 & 2 \\
7 & 4 \\
5 & 11
\end{pmatrix}
\quad 
===>
\quad 
8*A = \begin{pmatrix}
8 & 16 \\
56 & 32 \\
40 & 88
\end{pmatrix}
$$

## 1.2.3 Subtraction 
Difference between two matrixes 
A and B of some sizes can be write as:$$ C = A - B \quad or \quad C = A + (-B)$$
**FOR EXAMPLE:**
$$
A = \begin{pmatrix}
1 & 7 \\
4 & -2 
\end{pmatrix}
\quad 
B = \begin{pmatrix}
7 & -5 \\
8 & 9
\end{pmatrix}
\quad
\implies
\quad
C = A - B = 
\begin{pmatrix}
1 & 7 \\
4 & -2
\end{pmatrix}
-
\begin{pmatrix}
7 & -5 \\
8 & 9
\end{pmatrix}
=
\begin{pmatrix}
-6 & 12 \\
-4 & -11
\end{pmatrix}
$$
## 1.2.4 Multiplacation of 2 matrices.
Multiplication of 2 matrixes is possible if the number of column of first matrix be equal to the number of the rows of the second matrix.

$$ C_{m,b} = A_{m,n}  * B_{n,b} $$

**FOR EXAMPLE:** 
$$ A_{2x2} * B_{2x3} \implies possible \quad B_{2x2} * A_{3x2} \implies impossible$$
$$ A =\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} \quad \quad  \quad B = \begin{pmatrix} -2 & 7 & 5 \\ 0 & 10 & 11 \end{pmatrix}$$
$$
C = A * B = 
$$
> [!example] Bütün Xanalar Üzrə Matris Vurulması
> 
> **Açıqlama:** Hər bir xana özünə uyğun rənglə kodlaşdırılıb:
> 
> $$
> \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} 
> \cdot 
> \begin{pmatrix} -2 & 7 & 5 \\ 0 & 10 & 11 \end{pmatrix} 
> = 
> \begin{pmatrix} 
> \bbox[yellow, 3pt]{\color{black}{c_{11}}} & \bbox[navy, 3pt]{\color{white}{c_{12}}} & \bbox[orange, 3pt]{\color{black}{c_{13}}} \\ 
> \bbox[crimson, 3pt]{\color{white}{c_{21}}} & \bbox[purple, 3pt]{\color{white}{c_{22}}} & \bbox[darkgreen, 3pt]{\color{white}{c_{23}}} 
> \end{pmatrix}
> $$
> 
> ---
> 
> **Açıq Hesablama Mərhələsi:**
> $$
> \begin{pmatrix} 
> \bbox[yellow, 3pt]{\color{black}{1 \cdot (-2) + 2 \cdot 0}} & \bbox[navy, 3pt]{\color{white}{1 \cdot 7 + 2 \cdot 10}} & \bbox[orange, 3pt]{\color{black}{1 \cdot 5 + 2 \cdot 11}} \\ 
> \bbox[crimson, 3pt]{\color{white}{3 \cdot (-2) + 4 \cdot 0}} & \bbox[purple, 3pt]{\color{white}{3 \cdot 7 + 4 \cdot 10}} & \bbox[darkgreen, 3pt]{\color{white}{3 \cdot 5 + 4 \cdot 11}} 
> \end{pmatrix}
> $$
> 
> ---
> 
> **Hər Bir Xananın Ayrı-Ayrı İzahı:**
> * **$\bbox[yellow, 3pt]{\color{black}{c_{11}}}$ (1-ci sətir $\times$ 1-ci sütun):** $1 \cdot (-2) + 2 \cdot 0 = -2 + 0 = \bbox[yellow, 3pt]{\color{black}{-2}}$
> * **$\bbox[navy, 3pt]{\color{white}{c_{12}}}$ (1-ci sətir $\times$ 2-ci sütun):** $1 \cdot 7 + 2 \cdot 10 = 7 + 20 = \bbox[navy, 3pt]{\color{white}{27}}$
> * **$\bbox[orange, 3pt]{\color{black}{c_{13}}}$ (1-ci sətir $\times$ 3-cü sütun):** $1 \cdot 5 + 2 \cdot 11 = 5 + 22 = \bbox[orange, 3pt]{\color{black}{27}}$
> * **$\bbox[crimson, 3pt]{\color{white}{c_{21}}}$ (2-ci sətir $\times$ 1-ci sütun):** $3 \cdot (-2) + 4 \cdot 0 = -6 + 0 = \bbox[crimson, 3pt]{\color{white}{-6}}$
> * **$\bbox[purple, 3pt]{\color{white}{c_{22}}}$ (2-ci sətir $\times$ 2-ci sütun):** $3 \cdot 7 + 4 \cdot 10 = 21 + 40 = \bbox[purple, 3pt]{\color{white}{61}}$
> * **$\bbox[darkgreen, 3pt]{\color{white}{c_{23}}}$ (2-ci sətir $\times$ 3-cü sütun):** $3 \cdot 5 + 4 \cdot 11 = 15 + 44 = \bbox[darkgreen, 3pt]{\color{white}{59}}$
> 
> ---
> 
> **Yekun Nəticə:**
> $$
> \begin{pmatrix} 
> \bbox[yellow, 3pt]{\color{black}{-2}} & \bbox[navy, 3pt]{\color{white}{27}} & \bbox[orange, 3pt]{\color{black}{27}} \\ 
> \bbox[crimson, 3pt]{\color{white}{-6}} & \bbox[purple, 3pt]{\color{white}{61}} & \bbox[darkgreen, 3pt]{\color{white}{59}} 
> \end{pmatrix}
> $$
> 




