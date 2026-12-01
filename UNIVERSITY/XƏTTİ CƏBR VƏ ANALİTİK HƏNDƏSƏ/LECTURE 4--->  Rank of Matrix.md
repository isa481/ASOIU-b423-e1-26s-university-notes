#linear_algebra 
# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]]
## Paragraph 4.1 ----> Rank of Matrix 
The maximal order of non zero minors is called **the rank of matrix**.
The rank of matrix denoted by : 
- r(a) <= min(m:n) (m-> row n-> columns)
### Task №1 .Find the rank of the matrix

$A =\begin{pmatrix}1 & 2 & 3 & 4\\2 & -1 & 7 & 5\\-3 & 2 & -2 & 1\end{pmatrix}$

$r(A) \le min(3,4) =====>r(A) \le min(3)$ 
and 

$A=\begin{bmatrix}1 & 2 & 3\\2 & -1 & 7\\-3 & 2 & -2\end{bmatrix}\neq 0$ 


***SOLUTION ====>*** $r(A)=3$ 


### TASK №2 .Find the rank of matrix.
$$
A=\begin{pmatrix}
-4 & 0 & 8 & 0\\
-3 & 0 & 6 & 0 \\
-2 & 0 & 4 & 0 \\
-1 & 0 & 2 & 0
\end{pmatrix}
\quad 
r(A)\leq min(4:4) ===> r(A)\leq 4  
$$
1. $$
A=\begin{bmatrix}
-4 & 0 & 8 & 0\\
-3 & 0 & 6 & 0 \\
-2 & 0 & 4 & 0 \\
-1 & 0 & 2 & 0
\end{bmatrix}
\quad
= \quad 0$$
2. $$\begin{bmatrix}
-4 & 0 & 8 \\
-3 & 0 & 4 \\
-2 & 0 & 4 \\
-1 & 0 & 3
\end{bmatrix}
\quad 
=
\quad 
0 $$

3. $$
\begin{bmatrix}
0 & 8 & 0\\
0 & 6 & 0\\
0 & 4 & 0\\
0 & 3 & 0\\
\end {bmatrix}
\quad = \quad 0
$$
***There is no $4^{th}$ order non-zero minors.Lets check $3^{rd}$
4. $$
\begin{bmatrix}
-3 & 0 & 6 \\
-2 & 0 & 4 \\
-2 & 0 & 4
\end{bmatrix}
\quad = \quad 0
$$
5. $$
\begin{bmatrix}
0 & 6 & 0 \\
0 & 4 & 0 \\
0 & 2 & 0
\end{bmatrix}
 \quad = \quad 0 
 $$
***There is no $3^{rd}$ non-zero minors.Lets check $2^{nd}$ ordrers***
 6. $$
  \begin{bmatrix}
  -4 & 0\\
  -3 & 0
  \end{bmatrix}
   \quad = \quad 0 
   $$
   7. $$
 \begin{bmatrix}
 0 & 8 \\
 0 & 6 
 \end{bmatrix}
 \quad = \quad 0
   $$
   ***There is no $2^{nd}$ non-zero minors SO answer is ==> r(A) = 1***

### TASK №3 FİND THE RANK OF MATRİX
$$
A = \begin{pmatrix}
1 & 3 & 7 & 2 & 5 \\
-1 & 0 & 4 & 8 & 3 \\
3 & 6 & 10 & -4 & 7 
\end{pmatrix}
\quad \quad \quad 
r(A) \leq min(3:5)====> r(A)\leq 3 
$$
1) $$
\begin{bmatrix}
1 & 3 & 2 \\
-1 & 0 & 4\\
3 & 6 & 10
\end{bmatrix}
\quad = \quad 
0+36-42-0-24+30
\quad = \quad 0
$$
2) $$
\begin{bmatrix}
3 & 7 & 2 \\
0 & 4 & 8 \\
6 & 10 & -4
\end{bmatrix}
\quad = \quad
-4+0+336-48-240-0
 \quad = \quad 0
 $$
 3) $$
 \begin{bmatrix}
 7 & 2 & 5 \\
 4 & 8 & 3 \\
 10 & -4 & 7
 \end{bmatrix}
 \quad = \quad 
 392 + 60 - 80 -400 +14 - 56 
 \quad = \quad 0
 $$
 4) $$
 \begin{bmatrix}
 1 & 3 & 2 \\
 -1 & 0 & 3 \\
 3 & 6 & -4 
 \end{bmatrix}
 \quad = \quad
 0 + 72 -12 -0 -48  -12 - 0
 \quad = \quad 0
 $$
 5) $$
 \begin{bmatrix}
 1 & 3 & 5 \\
 -1 & 0 & 3 \\
 3 & 6 & 7
 \end{bmatrix}
 \quad = \quad 
 0 + 27 - 30 -10 -18 +21 \quad = \quad 0
 $$
 6) $$
 \begin{bmatrix}
 1 & 7 & 2 \\
 -1 & 4 & 8 \\
 3 & 10 & -4 \\

 \end{bmatrix}
 \quad = \quad 
 -16-168-20-24-80-28
 \quad = \quad 
 0
 $$
 7) $$
 \begin{bmatrix}
 1 & 7 & 5\\
 -1 & 4 & 3 \\
 3 & 10 &  7 

 \end{bmatrix}
 \quad = \quad 
 28 + 63 - 50 - 60 - 30 + 40
 \quad = \quad
 0
 $$
 8) $$
 \begin{bmatrix}
 3 & 7 & 5\\
 0 & 4 & 3 \\
 6 & 10 & 7 
 \end{bmatrix}
 \quad = \quad 
 84 + 0 + 126-120 -90-0
 \quad = \quad 0
 $$
 9) $$
 \begin{bmatrix}
 3 & 2 & 5 \\
 10 & 8 & 3 \\
 6 & -4 & 7 
 \end{bmatrix}
 \quad = \quad 
 0
 $$
 10) $$
 \begin{bmatrix}
 1 & 3 \\
 -1 & 0 
 \end{bmatrix}
 \quad = 
 3  \neq 0 
 $$***Then r(A) = 2
 